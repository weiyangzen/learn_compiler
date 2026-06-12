# Research: sources/linux/fs/ubifs/Makefile

## Purpose
The UBIFS Makefile defines the composite `ubifs.o` object and conditionally includes feature-specific implementation files.

## Important APIs/data structures
`obj-$(CONFIG_UBIFS_FS) += ubifs.o` builds UBIFS when selected. `ubifs-y` lists core objects for journal, file, directory, superblock, scanning, replay, log, commit, garbage collection, orphan handling, budgeting, space finding, TNC, compression, LPT, recovery, ioctl, debug, misc, and sysfs support. Conditional additions include `crypto.o` for `CONFIG_FS_ENCRYPTION`, `xattr.o` for `CONFIG_UBIFS_FS_XATTR`, and `auth.o` for `CONFIG_UBIFS_FS_AUTHENTICATION`.

## Control flow
Kbuild links all `ubifs-y` objects into `ubifs.o`. Feature config symbols decide whether optional crypto, xattr, and authentication translation units are included.

## Dependencies
The object list depends on the Kconfig feature symbols and on internal UBIFS headers shared across all listed source files. Authentication build coverage is tied to `auth.o`; budgeting and commit support are core and always included when UBIFS is enabled.

## Integration points
This file ties UBIFS feature selection to concrete implementation units. It is the build integration point for `auth.c`, `budget.c`, and `commit.c` in this work item.

## Risks
Missing core objects would produce link failures or incomplete filesystem behavior. Conditional feature objects must match Kconfig-selected APIs; for example authentication call sites must be guarded or `auth.o` must be present.

## Test/build signals
Signals include successful built-in and module builds for `CONFIG_UBIFS_FS`, with and without xattr, encryption, and authentication. Linker errors identify stale object lists or missing feature guards.
