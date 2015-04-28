Welcome to the drupal-hosting-platform wiki!

## Purpose
Create a simple, easy to install and easy to use open source [Drupal](https://www.drupal.org) hosting platform.


## What's wrong with [AEgir](http://www.aegirproject.org)?
I've never had success installing it :)

## Features
### Important features:
- One-click creation of Drupal websites
- Create websites from a custom template
- Automatically upgrade Drupal-core when a critical security hole is published
- Automatically upgrade modules when a critical security hole is published
- Site performance dashboards
- Security auditing dashboards

### Plugins:
#### Template plugins
- Enable/disable modules
- Custom users
- Custom permissions
- Custom roles
- Custom settings.php

#### Site plugins
- Availability: tcp check, http check
- Auto upgrade: check latest version of modules and Drupal-core
- Security: scan for possible security breach [modified files, database vulnerabilities]
- Clone: duplicate code & database to new site
- Backup: code & database
- Quick login: one-time login link

#### Distribution plugins
- Auto upgrade: automatically upgrade distro file to latest version
- Remote distro: fetch distro file from remote location [ftp, http, git]
- Revisions: store distro files in git repo
- Integrity guard: check SHA-256 fingerprint and/or digital signature to verify distro file is intact
- Authenticity guard: check digital signature to verify distro file hasn't been secretly altered
- Auto detect install profiles

[Create a feature request!](https://github.com/yonas/drupal-hosting-platform/issues)

## I found a bug!
[Submit a bug report](https://github.com/yonas/drupal-hosting-platform/issues)