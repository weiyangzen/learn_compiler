# Research: sources/linux/fs/hostfs/hostfs_user_exp.c

## Purpose
This file exports the hostfs user-helper symbols for GPL modules or built-in UML components.

## Important APIs and Data Structures
It uses `EXPORT_SYMBOL_GPL()` for every helper declared in `hostfs.h` and implemented in `hostfs_user.c`, including stat/access/open, directory iteration, read/write, seek/fsync, create/setattr, link operations, rename operations, and statfs.

## Control Flow
There is no runtime control flow beyond module symbol export declarations. When the object is linked, the listed helper functions become available to other GPL-compatible kernel objects in the UML build.

## Dependencies
The file depends on `<linux/module.h>` for export macros and `hostfs.h` for helper prototypes. It assumes the corresponding definitions from `hostfs_user.c` are linked into the build.

## Integration Points
The Makefile adds this object alongside `hostfs_user.o` when `CONFIG_HOSTFS` is enabled. The exported symbols are the bridge between UML host helper code and the rest of the hostfs implementation.

## Risks
The export list must match the helper ABI. Removing an export while keeping a caller would create link or module-load failures; exporting a helper without an implementation would fail at build time.

## Test and Build Signals
Build signals include successful symbol resolution for hostfs helper users. Runtime behavior is indirectly verified by hostfs operations that call the exported helpers without unresolved-symbol failures.
