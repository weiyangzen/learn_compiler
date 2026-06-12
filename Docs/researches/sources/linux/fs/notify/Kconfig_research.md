# Research: sources/linux/fs/notify/Kconfig

## Purpose
This Kconfig file defines the top-level `FSNOTIFY` symbol and includes configuration menus for dnotify, inotify, and fanotify.

## Important APIs/Data Structures
The only symbol defined here is `config FSNOTIFY` with `def_bool n`. It sources `fs/notify/dnotify/Kconfig`, `fs/notify/inotify/Kconfig`, and `fs/notify/fanotify/Kconfig`.

## Control Flow
Kconfig evaluation starts with `FSNOTIFY` defaulting off unless selected by a feature. The sourced child files can define notification backends that select `FSNOTIFY`.

## Dependencies
This file depends on the Kconfig source mechanism and the child Kconfig files existing at the stated paths.

## Integration Points
`DNOTIFY` and `FANOTIFY` select `FSNOTIFY`, causing the shared fsnotify core build entries in `fs/notify/Makefile` to become active.

## Risks
Because `FSNOTIFY` is not user-visible here and defaults to `n`, notification backends must correctly select it. Removing or renaming a sourced child Kconfig would break menu parsing.

## Test/Build Signals
Configuration tests should verify that enabling dnotify, inotify, or fanotify selects `FSNOTIFY`, and that disabling all child features leaves the shared core disabled.
