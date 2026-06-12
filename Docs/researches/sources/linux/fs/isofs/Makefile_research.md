# Research: sources/linux/fs/isofs/Makefile

## Purpose
This Makefile defines how the ISO9660 filesystem object is built from core and optional source files.

## Important APIs and Data Structures
`obj-$(CONFIG_ISO9660_FS) += isofs.o` builds the filesystem as built-in or module according to Kconfig. `isofs-y` contains the core object list: `namei.o`, `inode.o`, `dir.o`, `util.o`, `rock.o`, and `export.o`. `isofs-$(CONFIG_JOLIET)` adds `joliet.o`; `isofs-$(CONFIG_ZISOFS)` adds `compress.o`.

## Control Flow
There is no runtime control flow. Kbuild combines selected objects into `isofs.o`, and module initialization comes from `inode.c`.

## Dependencies
The file depends on symbols from `Kconfig`: `CONFIG_ISO9660_FS`, `CONFIG_JOLIET`, and `CONFIG_ZISOFS`.

## Integration Points
The object list mirrors source-level integration: core mount/inode/directory/export/Rock Ridge support is always part of isofs, while Joliet and transparent compression are conditional.

## Risks
Missing an object here would produce unresolved symbols or silently remove functionality. Conditional compilation must match declarations in headers such as `zisofs.h` and guarded calls in `inode.c`.

## Test and Build Signals
Build signals are successful `isofs.o` linkage in all configuration combinations and module creation when `ISO9660_FS=m`.
