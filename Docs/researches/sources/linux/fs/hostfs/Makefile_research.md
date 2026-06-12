# Research: sources/linux/fs/hostfs/Makefile

## Purpose
This Makefile defines how the User-Mode Linux hostfs filesystem objects are built and linked.

## Important APIs and Data Structures
The key build variables are `hostfs-objs`, `hostfs-builtin-$(CONFIG_HOSTFS)`, `obj-y`, and `obj-$(CONFIG_HOSTFS)`. The main hostfs composite object contains `hostfs_kern.o`; the UML host helper objects `hostfs_user.o` and `hostfs_user_exp.o` are added to built-in objects when hostfs is enabled.

## Control Flow
Kbuild first assigns the composite object list for `hostfs.o`. When `CONFIG_HOSTFS` is enabled, user-side helper objects are included in the built-in object lists and the hostfs filesystem object is selected. The file then includes `arch/um/scripts/Makefile.rules`, tying this directory into UML-specific build rules.

## Dependencies
The build depends on the UML architecture build environment, `CONFIG_HOSTFS`, and the Kbuild composite-object convention. `hostfs_user.o` and `hostfs_user_exp.o` depend on hostfs helper declarations from `hostfs.h`.

## Integration Points
This file connects the kernel VFS implementation in `hostfs_kern.c` with UML host syscall adapters in `hostfs_user.c` and exported helper symbols in `hostfs_user_exp.c`.

## Risks
Because hostfs is UML-specific, using ordinary filesystem Kbuild expectations without the UML rules include could break helper compilation or symbol export. Misplacing helper objects between composite and built-in lists could leave `hostfs_kern.o` unable to resolve host operation wrappers.

## Test and Build Signals
Build signals include successful UML kernel builds with `CONFIG_HOSTFS=y` or module selection where supported. A runtime smoke signal is a UML guest mounting `hostfs` and performing basic directory and file operations through the built helper objects.
