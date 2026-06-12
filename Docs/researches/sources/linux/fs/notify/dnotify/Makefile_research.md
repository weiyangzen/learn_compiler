# Research: sources/linux/fs/notify/dnotify/Makefile

## Purpose
This Makefile builds the dnotify implementation when configured.

## Important APIs/Data Structures
The single Kbuild rule is `obj-$(CONFIG_DNOTIFY) += dnotify.o`.

## Control Flow
Kbuild includes `dnotify.o` only when `CONFIG_DNOTIFY` is enabled.

## Dependencies
The object depends on the dnotify C source and the shared fsnotify core selected by Kconfig.

## Integration Points
This file links Kconfig's `DNOTIFY` symbol to `sources/linux/fs/notify/dnotify/dnotify.c`.

## Risks
The rule is simple; the main risk is configuration mismatch where `CONFIG_DNOTIFY` is enabled without `CONFIG_FSNOTIFY`, which Kconfig is expected to prevent.

## Test/Build Signals
Build tests should confirm `dnotify.o` appears only with `CONFIG_DNOTIFY=y` and links cleanly with fsnotify core objects.
