# Research: sources/linux/drivers/mtd/Makefile

## Purpose

`drivers/mtd/Makefile` maps MTD Kconfig symbols to kernel objects and subdirectories. It builds the MTD core, optional user-facing translation layers, partition parsers, chip/map/device/NAND/test subtrees, and optional SPI NOR, UBI, and HyperBus directories.

## Important APIs and Data Structures

- `obj-$(CONFIG_MTD) += mtd.o` builds the core MTD aggregate object.
- `mtd-y` lists the core object members: `mtdcore.o`, `mtdsuper.o`, `mtdconcat.o`, `mtdpart.o`, and `mtdchar.o`.
- `mtd-$(CONFIG_MTD_VIRT_CONCAT)` conditionally adds `mtd_virt_concat.o`.
- `obj-$(CONFIG_MTD_BLKDEVS)`, `obj-$(CONFIG_MTD_BLOCK)`, and related lines build user/translation modules.
- `nftl-objs` and `inftl-objs` define multi-object composite modules.
- `obj-y += chips/ lpddr/ maps/ devices/ nand/ tests/` descends into common MTD subdirectories.
- Optional subdirectory descent for `spi-nor/`, `ubi/`, and `hyperbus/` is controlled by their Kconfig symbols.

## Control Flow

The kernel build system evaluates `obj-*` assignments after Kconfig resolution. If `CONFIG_MTD` is enabled, it links `mtd.o` from the `mtd-y` members and any conditional `mtd-*` members. Independent module-style users are added according to their own symbols. Subdirectory traversal happens unconditionally for the main MTD subtrees listed under `obj-y`, allowing each child Makefile to decide what to build from its own symbols. SPI NOR, UBI, and HyperBus subtrees are traversed only when selected.

## Dependencies

This file depends on kbuild variable conventions and the Kconfig symbols defined in `drivers/mtd/Kconfig` and child Kconfig files. The object names must match source files in the MTD tree.

## Integration Points

- Consumes top-level MTD symbols such as `CONFIG_MTD`, `CONFIG_MTD_BLOCK`, `CONFIG_NFTL`, and `CONFIG_MTD_UBI`.
- Delegates hardware-specific object selection to child Makefiles such as `drivers/mtd/chips/Makefile`.
- Produces core objects used by MTD chip, map, NAND, UBI, and userspace-facing drivers.

## Risks

- Unconditional descent into `tests/` is safe only because the tests subdirectory must gate its own objects; incorrect child Makefile rules could build dangerous test code unexpectedly.
- Composite module definitions for NFTL/INFTL must stay in sync with source file names; missing members cause build failures only for specific configs.
- Moving core functionality between `mtd-y` and optional objects can change built-in versus module linkage and symbol availability.

## Test and Build Signals

- Build matrix should include `CONFIG_MTD=y`, `CONFIG_MTD=m`, and representative optional users.
- `CONFIG_MTD_VIRT_CONCAT=y` should add `mtd_virt_concat.o` to the core aggregate.
- Enabling `CONFIG_NFTL` or `CONFIG_INFTL` should produce composite modules containing both core and mount objects.
- Enabling child subsystems should trigger descent into the expected subdirectories without requiring unrelated MTD users.
