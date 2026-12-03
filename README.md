# heroku-php-extensions

Extra PHP extensions for apps built with the official
[heroku/php buildpack](https://github.com/heroku/heroku-buildpack-php), on Heroku or on Dokku (herokuish).
The buildpack stays stock; this repo is only a **platform package repository** it reads extensions from.

| Extension | Version | Stack | PHP |
|---|---|---|---|
| `pdo_duckdb` | 2.0.1.2 ([pdo-duckdb-php](https://github.com/thomas-0816/pdo-duckdb-php), DuckDB 2.0.1 built in) | heroku-24 (amd64) | 8.5 |

## Use it in an app

1. Point the buildpack at this repository, limited to the extensions it carries:

   ```bash
   # Dokku
   dokku config:set <app> HEROKU_PHP_PLATFORM_REPOSITORIES="https://raw.githubusercontent.com/survos/heroku-php-extensions/main/heroku-24-amd64/packages.json?composer-repository-only=ext-pdo_duckdb"
   # Heroku
   heroku config:set HEROKU_PHP_PLATFORM_REPOSITORIES="https://raw.githubusercontent.com/survos/heroku-php-extensions/main/heroku-24-amd64/packages.json?composer-repository-only=ext-pdo_duckdb"
   ```

   Heroku's own repository is still used for PHP and every other extension.

2. Require the extension in `composer.json`, so the lock file carries it:

   ```json
   "require": { "ext-pdo_duckdb": "*" }
   ```

   On a machine without the driver, lock with `composer update --ignore-platform-req=ext-pdo_duckdb`.

3. Deploy. The build log shows `- pdo_duckdb (2.0.1.2)` among the installed extensions.

## How it works

`bin/build` downloads the upstream prebuilt `php<minor>-x86_64-linux-glibc` (non-thread-safe) binary,
puts it at `lib/php/extensions/<api-dir>/pdo_duckdb.so` in a tarball, and writes
`heroku-24-amd64/packages.json`. The tarballs are attached to a GitHub release named
`pdo_duckdb-<version>`. Nothing is compiled; upstream links DuckDB in statically (the `.so` is ~74 MB).

```bash
bin/build             # build into dist/, rewrite packages.json
bin/build --release   # also create the release and upload the tarballs
```

New driver release: bump `VERSION` in `bin/build`, run `bin/build --release`, commit `packages.json`.
New PHP minor (8.6): add `8.6:<api-dir>` to `PHP_API` in `bin/build` once Heroku ships that PHP for heroku-24.
`bin/test` loads every built tarball into Heroku's own PHP in a `heroku/heroku:24` container.

The DuckDB binary needs an x86-64 CPU with AVX2.
