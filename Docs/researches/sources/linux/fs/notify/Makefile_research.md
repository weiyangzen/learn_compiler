# Research: sources/linux/fs/notify/Makefile

## Purpose
This Makefile controls compilation of the shared fsnotify core and descends into notification backend subdirectories.

## Important APIs/Data Structures
`obj-$(CONFIG_FSNOTIFY)` adds `fsnotify.o`, `notification.o`, `group.o`, `mark.o`, and `fdinfo.o`. Unconditional `obj-y` entries descend into `dnotify/`, `inotify/`, and `fanotify/`.

## Control Flow
When `CONFIG_FSNOTIFY=y`, the shared core objects are built into the kernel. The subdirectories are always visited, but their own Makefiles gate backend objects by their feature symbols.

## Dependencies
The Makefile depends on Kbuild variables and the child directories' Makefiles. Core object compilation depends on `CONFIG_FSNOTIFY`.

## Integration Points
This file connects top-level fsnotify configuration to the compiled core used by dnotify, inotify, and fanotify backends.

## Risks
Unconditional subdirectory descent is harmless only if child Makefiles correctly guard objects. Missing core objects when a backend selects `FSNOTIFY` would cause link failures.

## Test/Build Signals
Build matrix checks should cover `CONFIG_FSNOTIFY=n`, `CONFIG_DNOTIFY=y`, and `CONFIG_FANOTIFY=y` to ensure correct object inclusion and no missing symbols.
