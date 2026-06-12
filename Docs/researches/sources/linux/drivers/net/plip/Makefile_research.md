# Research: sources/linux/drivers/net/plip/Makefile

## Purpose
This Makefile connects the PLIP driver object to the kernel build according to the `CONFIG_PLIP` Kconfig symbol.

## Important APIs and data structures
The only build rule is `obj-$(CONFIG_PLIP) += plip.o`, which instructs kbuild to compile and link `plip.o` when PLIP is enabled.

## Control flow
There is no runtime control flow. During kbuild evaluation, `CONFIG_PLIP=y` links `plip.o` into the built-in objects for this directory, while `CONFIG_PLIP=m` builds it as a module.

## Dependencies
The Makefile depends on kbuild conventions and the `CONFIG_PLIP` symbol defined in the adjacent Kconfig file.

## Integration points
It integrates with the kernel networking driver build system. The output object corresponds to the module name described by the Kconfig help text.

## Risks
The Makefile is intentionally minimal. The main risk is configuration mismatch: if `CONFIG_PLIP` is not selected, no PLIP object is built.

## Test and build signals
Build signals are visible in kernel build output: with `CONFIG_PLIP=y`, `plip.o` is compiled into the kernel; with `CONFIG_PLIP=m`, a `plip.ko` module is produced; with `CONFIG_PLIP` unset, this Makefile contributes no objects.
