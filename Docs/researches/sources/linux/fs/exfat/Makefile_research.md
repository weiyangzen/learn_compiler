# Research: sources/linux/fs/exfat/Makefile

## Purpose

This Makefile wires the exFAT filesystem implementation into the kernel build. It defines the module/built-in target and the object files that compose `exfat.o`.

## Important APIs/data structures

- `obj-$(CONFIG_EXFAT_FS) += exfat.o` makes the aggregate exFAT object conditional on the Kconfig symbol.
- `exfat-y` lists the component objects: `inode.o`, `namei.o`, `dir.o`, `super.o`, `fatent.o`, `cache.o`, `nls.o`, `misc.o`, `file.o`, and `balloc.o`.

## Control flow

There is no runtime control flow. At build time, Kbuild links the listed objects into `exfat.o` when `CONFIG_EXFAT_FS` is enabled.

## Dependencies

The Makefile depends on Kbuild conventions and `CONFIG_EXFAT_FS`. It references `super.o`, which is not in this work item, plus the exFAT files researched in this group.

## Integration points

The object list defines the integration contract between the source files: headers provide declarations, and Kbuild links all implementation objects into one filesystem driver. The aggregate object becomes either built-in filesystem support or the `exfat` module.

## Risks

Removing an object breaks exported symbol resolution across the exFAT implementation. Adding an object without matching Kconfig dependencies can create build failures. Object ordering is usually not semantic here, but missing initialization code such as `cache.o` or `super.o` would break module load.

## Test/build signals

A configured kernel with `CONFIG_EXFAT_FS=y` should link exFAT into vmlinux; `CONFIG_EXFAT_FS=m` should produce the `exfat` module. Link errors are the strongest signal for omitted or mismatched exFAT object files.
