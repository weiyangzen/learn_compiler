# Research: sources/linux/drivers/w1/Makefile

## Purpose
This Makefile builds the top-level Dallas 1-Wire core and descends into the master and slave driver subdirectories.

## Important APIs/data structures
`obj-$(CONFIG_W1) += wire.o` creates the W1 core object when the subsystem is enabled. `wire-objs` composes that object from `w1.o`, `w1_int.o`, `w1_family.o`, `w1_netlink.o`, and `w1_io.o`. `obj-y += masters/ slaves/` tells kbuild to visit both subdirectories.

## Control flow
Kbuild evaluates `CONFIG_W1` to decide whether the core aggregate object is built. The subdirectories are always visited, but their own Makefiles gate individual driver objects on their config symbols.

## Dependencies
The Makefile depends on the W1 core source files named in `wire-objs`, the `masters/` and `slaves/` subdirectories, and `CONFIG_W1` from the top-level W1 Kconfig.

## Integration points
The top-level W1 Kconfig controls `CONFIG_W1`, while `drivers/w1/masters/Makefile` and the slave equivalent consume per-driver symbols. This file is the build bridge between Kconfig selection and W1 subsystem object generation.

## Risks
The subdirectories are visited even when `CONFIG_W1` is disabled, so their internal Makefiles must correctly gate all objects. Renaming any core file requires updating `wire-objs`; otherwise the `wire.o` aggregate fails to build.

## Test/build signals
Build with `CONFIG_W1=y` and `CONFIG_W1=m` should compile the aggregate core object from all listed components. With `CONFIG_W1=n`, no `wire.o` should be produced, though kbuild may still evaluate subdirectory Makefiles.
