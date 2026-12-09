# Changelog

Every release of apogee-scheduler, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.2.6 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-support 0.2.1, apogee-queue 0.3.4, apogee-console 0.2.5, apogee-container 0.2.1, apogee-events 0.2.1, grav-cache 0.2.5.

## 0.2.5 (2026-11-28)

### Fixes

- A Redis connection shared by several threads (the cache, session and queue-dashboard stores, used by a multi-threaded server or queue worker) no longer mixes up replies or stalls: every command is one locked round trip (grav-redis 0.2.2). Uses the new releases of apogee-console, apogee-queue, grav-cache.

## 0.2.4 (2026-11-27)

### Fixes

- Database connections that the server dropped while idle (MySQL's `wait_timeout`, a restart, a proxy's idle limit) reconnect on their next use instead of failing with "server has gone away" (grav-db 0.2.1). Uses the new releases of apogee-console, apogee-queue, grav-cache.

## 0.2.3 (2026-11-25)

### Dependencies

- Uses apogee-queue 0.3.1, apogee-console 0.2.2, grav-cache 0.2.2 (from their GitHub tags).

## 0.2.2 (2026-11-21)

### Requirements

- Uses apogee-queue v0.3.0.

## 0.2.1 (2026-11-20)

### Requirements

- Uses the 0.2.1 releases of apogee-queue, apogee-console and grav-cache.

## 0.2.0 (2026-11-20)

### Requirements

- Needs grav 1.9.0 or later, and uses the 0.2.0 releases of the packages it
  depends on.

## 0.1.1 (2026-11-19)

- Uses the newer releases of apogee-queue, grav-db, apogee-console, grav-cache, grav-orbit (faster row loading and query building in grav-orbit and grav-db).

## 0.1.0 (2026-11-19)

The first tagged release. Needs grav 1.7.0 or newer.

Scheduled tasks for [Apogee](https://github.com/venomous-maker), as Laravel's scheduler. A task can be a function, a queued job, a console command or a shell command. Each task has:
