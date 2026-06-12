# Research: sources/linux/fs/notify/fanotify/Kconfig

## Purpose
This Kconfig file configures fanotify and optional fanotify permission checking.

## Important APIs/Data Structures
It defines `config FANOTIFY`, which selects `FSNOTIFY` and `EXPORTFS`, and `config FANOTIFY_ACCESS_PERMISSIONS`, which depends on `FANOTIFY`.

## Control Flow
Enabling `FANOTIFY` activates filesystem-wide access notification support and required infrastructure. Enabling `FANOTIFY_ACCESS_PERMISSIONS` allows fanotify listeners to make access decisions for permission events.

## Dependencies
Fanotify depends on fsnotify and exportfs because fanotify can report file handles. Permission checking depends on fanotify being enabled.

## Integration Points
`CONFIG_FANOTIFY` drives the fanotify Makefile and shared fsnotify core. `CONFIG_FANOTIFY_ACCESS_PERMISSIONS` affects permission-event code paths in the broader fanotify implementation.

## Risks
The help text says "If unsure, say Y" for fanotify but the default is `n`, so distribution configs need explicit policy. Permission checking changes access-control behavior and must be tested carefully when enabled.

## Test/Build Signals
Configuration tests should verify fanotify selects `FSNOTIFY` and `EXPORTFS`, permission checking cannot be enabled without fanotify, and builds succeed with fanotify both enabled and disabled.
