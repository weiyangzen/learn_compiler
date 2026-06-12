# Research: sources/linux/drivers/mtd/ubi/Makefile

## Purpose
This Makefile builds the UBI core and optional UBI companion modules according to Kconfig symbols.

## Important APIs/data structures
`obj-$(CONFIG_MTD_UBI) += ubi.o` creates the core composite object. `ubi-y` lists core components including volume table, volume management, update, build, cdev, kapi, EBA, IO, wear leveling, attach, misc, and debug. Conditional additions include `fastmap.o` and `block.o`.

## Control flow
Kbuild includes `ubi.o` when `CONFIG_MTD_UBI` is enabled. It appends optional objects based on `CONFIG_MTD_UBI_FASTMAP` and `CONFIG_MTD_UBI_BLOCK`. Separate optional objects are built for gluebi and NVMEM.

## Dependencies
The Makefile depends on the Kconfig symbols from the same directory and on all listed source files being available in the UBI directory.

## Integration points
It connects `attach.c` and `block.c` from this work item into the broader UBI build. Optional objects align with Kconfig options described in `Kconfig`.

## Risks
Ordering inside `ubi-y` matters for composite object linkage only insofar as all required symbols must be present. Conditional omission of `block.o` means APIs like `ubiblock_init()` must be guarded elsewhere by config.

## Test/build signals
With core UBI enabled, `ubi.o` should contain `attach.o`. Enabling Fastmap or UBI block should add `fastmap.o` or `block.o`; enabling gluebi or NVMEM should produce separate objects.
