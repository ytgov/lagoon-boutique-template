# Government of Yukon Lagoon Drupal 11 Template

## Introduction

This template is the starting point for all new "boutique" Drupal CMS websites
hosted by ICT - eServices.
A boutique website is one that has received approval to exist separately from
[yukon.ca](https://yukon.ca) or that is too large or technically complex to be
implemented as a campaign site within yukon.ca's CMS.

Once a new repository is created from this template, the website built from that
repo can run:

- locally in a development containerized environment managed by `ddev`,
- hosted atop the eServices Platform in either a TEST or PROD environment, or
- hosted atop the amazee.io Lagoon Platform under eServices' account.

## Contents

- [What the template provides](#what-the-template-provides)
- [Requirements](#requirements)
- [Creating a new site](#creating-a-new-site)
- [Settings and environments](#settings-and-environments)
- [Keeping a site up to date](#keeping-a-site-up-to-date)
- [Deployment](#deployment)
- [Yukon SSO (OpenID Connect)](#yukon-sso-openid-connect)
- [YG Feedback as a Service for Drupal](#yg-feedback-as-a-service-for-drupal)
- [Template branches](#template-branches)
- [How to Contribute](#how-to-contribute)
- [Licence](#licence)

## What the template provides

The template builds on the
[boutique base image](https://github.com/ytgov/lagoon-boutique-base-image)
(the "base"): a Composer package that provides Drupal core, Drush and the YG
standard contrib modules, and the Docker images sites run on. The template adds
the configuration and files every site starts with:

- **`composer.json`** requiring `ytgov/lagoon-boutique-base-image: ^11.0`,
  locked to the latest base release, with patching turned on so the base's
  patches apply. **`lagoon/*.dockerfile`** build from the base images at the
  same release; the canary fails if the two disagree.
- **Configuration** (`config/sync`) for a bilingual English/French site with
  `/en` and `/fr` path prefixes, the Olivero theme (Claro for
  administration), and the YG standards, with every base module enabled:
  - Yukon SSO login through MyYukon, with no password login in production
    ([below](#yukon-sso-openid-connect)).
  - Search with Search API (a `search` view at `/search`, a database server;
    core Search isn't installed), and Facets as Views exposed filters (none
    configured).
  - Breadcrumbs from the main menu (Menu Breadcrumb), with Easy Breadcrumb
    for pages outside it.
  - Menu link translations with their own URLs (Translatable menu link URI).
  - Translation Management (TMGMT) with file exchange; exported files are
    private.
  - The Feedback as a Service link
    ([below](#yg-feedback-as-a-service-for-drupal)).
  - Drupal's own form validation messages instead of the browser's
    (`enable_html5_validation` off).
- **Settings files** for each environment type
  ([below](#settings-and-environments)), with the super user turned off.
- **GitHub workflows:** a canary on every push and pull request
  (`.github/workflows/canary.yml`), and Dependabot pull requests for new base
  releases (`.github/dependabot.yml`).

## Requirements

- Docker (Docker Desktop, OrbStack or Colima) and [DDEV](https://ddev.com).
  Run Composer and Drush through DDEV (`ddev composer …`, `ddev drush …`).
- For amazee.io: the Lagoon CLI, installed and configured.
- The base images are amd64 only. On Apple Silicon, building a site's images
  needs `--platform linux/amd64`; DDEV is unaffected.

## Creating a new site

Ask eServices to provide a Drupal instance name for this project.
Instances made from this template have names beginning with `lagoon-` and
contain only alphanumeric or hyphen characters.

1. Create the repository from this template on GitHub ("Use this template").
   That copies the default branch's files only: apply the
   [repository settings](https://github.com/ytgov/lagoon-boutique-base-image#github-repository-settings)
   (rulesets, security, Actions) by hand. A site works on a release branch,
   such as `release-1`.
2. Replace "lagoon-boutique-template" with the instance name in
   `.ddev/config.yaml`, `composer.json` (also its `description`),
   `.lagoon.yml` (project, routes and the `drush sql-sync` alias) and
   `docker-compose.yml`. Set the site's name in
   `config/sync/system.site.yml`. The site email address should stay
   `eservices@yukon.ca` unless eServices advises otherwise.
3. Set the site's Matomo site ID (`site_id` in
   `config/sync/matomo.settings.yml`); ask eServices for it.
   `config/sync` holds production values, so non-production environments
   override it ([below](#settings-and-environments)).
4. Start DDEV and install the site from the configuration:
   ```bash
   ddev start
   ddev composer install
   ddev drush site:install --existing-config -y
   ddev drush cst
   ```
   The installer imports the French interface translations and gives its
   account (uid 1, `admin`) the administrator role. Sign in with
   `ddev drush user:login`. `cst` should report no differences; see
   [Translation drift](#translation-drift) if French configuration differs.
5. Check the status report (`/admin/reports/status`). These warnings are
   expected:
   - OpenID Connect's prompt and "connect existing users" settings (see
     [Login standards](#login-standards)), and an openid_connect release newer
     than the base's pinned version.
   - Color Field's two optional widget libraries.
   - "YG Feedback as a Service" until the service names are set.
   - In DDEV only: "Configuration files" (the development settings skip
     permission hardening).
6. Export and commit the changes (`ddev drush cex`), then push the release
   branch. The canary workflow builds the site from scratch and tests it.

## Settings and environments

`config/sync` holds production values. Other environments override them in
settings files, so `drush cex` never exports their values.

- `settings.php` loads `all.settings.php` and `all.services.yml` everywhere.
  When `LAGOON_ENVIRONMENT_TYPE` is set, it also loads that type's files
  (`production.*` or `development.*`), and when `LAGOON_ENVIRONMENT` is set,
  that environment's (`<environment>.settings.php`, if there is one). Last, it
  loads `settings.local.php`, if there is one.
- DDEV sets `LAGOON_ENVIRONMENT_TYPE=development`: CSS/JS aggregation and the
  Twig cache are off, errors are verbose, and Matomo uses the development site
  (4). Run `ddev drush cr` after changing them.
- On Lagoon, `settings.php` sets the database, hash salt, reverse proxy and
  trusted hosts from Lagoon's variables.
- On other servers (the eServices LAMP platform), copy
  `web/sites/default/example.settings.local.php` to `settings.local.php`
  (git ignores it; mode 640) and fill in that environment's database, hash
  salt, trusted hosts, reverse proxy, Matomo override and
  [Yukon SSO](#yukon-sso-openid-connect) values.
- The super user is off (`security.enable_super_user: false`): uid 1 has only
  its roles' permissions.

## Keeping a site up to date

When the base is released, Dependabot opens a pull request on the site that
updates `composer.lock` and `lagoon/*.dockerfile` together. Check the canary,
then merge. On those pull requests, use **Update branch** in GitHub, not
`@dependabot rebase`, which Dependabot ignores on grouped updates.

To update by hand, `boutique bump` (the base's `scripts/boutique.sh`) updates
the lock, the Dockerfiles and the MariaDB image in `docker-compose.yml`, then
checks the local site. Without it:
`ddev composer update ytgov/lagoon-boutique-base-image -W`, and set the same
release in `lagoon/*.dockerfile` and the base release's MariaDB image in
`docker-compose.yml`.

A site's canary uses the `scripts/canary.sh` of the base release it's on, so
new checks reach a site with its next base update.

### Translation drift

Installing or updating a module downloads the current French translations from
localize.drupal.org, and Drupal writes the ones that appear in configuration
into `config/sync/language/fr`. When translators change those strings, a fresh
install (the canary) or a `drush locale:update` on a server makes the French
configuration differ from `config/sync`, and `cst` fails. That isn't caused by
the change under test: export the new translations (`ddev drush cex`, keeping
only the `language/fr` files) and commit them.

### Security advisories

Composer 2.9 and later refuse to install a package with a security advisory.
When an advisory can't be fixed yet (for example, every Drupal core requires
the affected version), the base mutes it for a limited time in
`.github/security-mutes`, and each repository that runs `composer update` lists
it in `config.audit.ignore` in its `composer.json`. Remove both once a fix can
be installed. See the base's
[Muting an advisory](https://github.com/ytgov/lagoon-boutique-base-image#muting-an-advisory).

## Deployment

- **Lagoon:** `.lagoon.yml` runs `drush cr`, `updb`, `cim` and `cr` after each
  rollout, and takes a database dump before it.
- **The eServices LAMP platform:** deployments are manual; the internal
  deployment wiki is the reference. After `git pull --ff-only` and
  `composer install --no-dev --optimize-autoloader`, run:
  ```bash
  drush cr
  drush updb -y
  drush cim -y
  drush locale:check && drush locale:update
  drush cim -y
  drush cst
  drush cr
  ```
  The `locale` step imports updated interface translations, which can change
  French configuration; the second `cim` puts `config/sync`'s back, and `cst`
  should then be clean. Installing a module during `cim` can also re-apply
  older stored translations, which the same steps fix.

Write the site's own deployment steps (environments, settings, variables,
first install) in a `DEPLOYMENT.md` in its repository.

## Yukon SSO (OpenID Connect)

Staff sign in with MyYukon through Yukon SSO, the OpenID Connect client
`generic` (redirect URL `/openid-connect/generic`). Its credentials and
endpoints differ for each environment (DEV, UAT, PROD), so `config/sync` holds
the placeholder `SEELOCALSETTINGS` and `settings.php` reads the real values
from these environment variables:

| Variable | Client setting |
|---|---|
| `OIDC_CLIENT_ID` | Client ID |
| `OIDC_CLIENT_SECRET` | Client secret |
| `OIDC_AUTHORIZATION_ENDPOINT` | Authorization endpoint |
| `OIDC_TOKEN_ENDPOINT` | Token endpoint |
| `OIDC_USERINFO_ENDPOINT` | UserInfo endpoint |

- On Lagoon, set them as runtime environment variables for each environment.
- On other servers, set them with `putenv()` in `settings.local.php` (see
  `example.settings.local.php`).

Without all five, the client is turned off and the password login form shows
(`settings.php` overrides the button display to "Hidden"), as in DDEV and the
canary. With them, the login page shows only the "Log in with MyYukon" button,
and there's no password login at all (see below).

Never enter real values in the client's settings form: they would be saved to
config and exported to git. The canary fails if `config/sync` holds anything
other than the placeholder.

### Login standards

- **No prompt.** The client sends no `prompt`. MyYukon passes it on to Entra
  ID, which rejects it combined with the one MyYukon adds ("AADSTS90023:
  Unsupported 'prompt' value"). openid_connect 3.x gives new clients `login`,
  so check this after adding a client or upgrading from 1.x. The status report
  warns about it; that's expected. The canary fails if a client has a prompt.
- **No self-registration.** *Override registration settings* is off, so only
  existing accounts can sign in. An administrator creates each account; it's
  linked to MyYukon on its first sign-in by email (*Automatically connect
  existing users*, on). That's safe only if the site's MyYukon sign-in
  comes from Entra ID, which owns staff email addresses: confirm it with the
  MyYukon team for each site.
- **No password login.** "OpenID buttons display in user login form" is
  "Force replace" (`force_replace`), so the password form doesn't show, not
  even with `?showcore`. A password login bypasses MyYukon's sign-in checks,
  and removing someone's MyYukon access wouldn't remove it.
- **No password reset or JSON login.** The `myyukon_login` module (package
  `ytgov/myyukon-drupal-login`, required by the base) turns off
  `/user/password` (the canary checks it returns 403) and the JSON login
  (`POST /user/login?_format=json`, which accepts a password whatever the
  login page shows; it exists whenever the serialization module is on), and
  removes the login page's tabs. Staff have no passwords, and a reset would
  let anyone who can read a staff mailbox give the account one.
- **Break-glass access** is `drush user:login <name>` from a shell on the
  server, for a named administrator who normally signs in with MyYukon. It
  doesn't work for blocked accounts. Once named administrators can sign in,
  block the installer's account (`drush user:block admin`) on each server.
- **Button text.** `myyukon_login` labels the button "Log in with MyYukon". It
  has no French translation yet: add one as an interface translation of that
  string on each site.

## YG Feedback as a Service for Drupal

The `yg_feedback` module (package `ytgov/yg-drupal-feedback`, required by the
base) adds the Government of Yukon "Feedback as a service" link: a block that
opens eServices' feedback form, which sends responses to the department's
SharePoint list. It's enabled, and its block is placed in Olivero's
`footer_bottom` region, but it shows nothing until the site sets its service
name. The status report warns until then.

For a new site:

1. Ask eServices to add the service to the Services Inventory (English and
   French names, department) and to check the department's SharePoint list.
2. At `/admin/config/services/feedback`, set the names, exactly as in the
   inventory, the style (minimal or detailed) and how the form opens: a new
   tab (the default) or the same tab. Government of Yukon guidance is not to
   use the popup window; the modal needs the forms server to allow framing,
   which it doesn't yet. (The new and same tab modes need version 1.2.0 of
   the module.)
3. Place the block in the site's own theme, style it (custom properties,
   classes or extra classes), and export the config.

The details, including the CSS custom properties, are in
the module's [README](https://github.com/ytgov/yg-drupal-feedback#readme).

## Template branches

Template branches mirror the base's: `prod11` builds on base `v11.*` releases
and never changes Drupal major version. The default branch is the major new
sites start on. When a `prod12` exists, `git diff prod11 prod12` is the recipe
for upgrading an existing site. The template has no release tags: it's
versioned by its branches, and always tracks the latest base release.

## How to Contribute

See [CONTRIBUTING.md](CONTRIBUTING.md)

## Licence

Unless otherwise noted, the source code of this project is distributed under the
[MIT License](LICENSE).
