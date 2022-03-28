```
$ mkdir dacapo
$ cd dacapo
$ git clone git@github.com:ucan-lab/docker-laravel.git laravel-dacapo-docker
$ git clone git@github.com:ucan-lab/laravel-dacapo.git
```

`laravel-dacapo-docker/infra/docker/php/Dockerfile`

```
FROM php:8.0-fpm-bullseye AS base
```

Add to `services.app.volumes` of `laravel-dacapo-docker/docker-compose.yml`

```
services:
  app:
    # Add
    volumes:
      - type: bind
        source: ../laravel-dacapo
        target: /packages/laravel-dacapo
```

Create a Laravel project.

```
$ cd laravel-dacapo-docker
$ make create-project
```

Git initialize.

```
$ rm -rf .git
$ git init
$ git add .
$ git commit -m "first commit"
```

Edit `composer.json`

```
    "repositories": [
        {
            "type": "path",
            "url": "/packages/laravel-dacapo",
            "symlink": true
        }
    ],
```

Install `ucan-lab/laravel-dacapo`

```
$ docker compose exec app bash
$ composer require --dev ucan-lab/laravel-dacapo
```

```
$ git add .
$ git commit -m "chore composer require --dev ucan-lab/laravel-dacapo"
```

```
$ docker compose exec app bash
$ cd /packages/laravel-dacapo
$ composer install
$ make composer-install-tools
```
