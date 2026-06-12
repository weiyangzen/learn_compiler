# Research: sources/linux/drivers/mtd/nand/raw/Makefile

## Purpose

`raw/Makefile` maps raw NAND Kconfig symbols to Kbuild objects and subdirectories. It builds the shared raw NAND core aggregate and conditionally links each controller driver selected by `raw/Kconfig`.

## Important APIs/Data Structures

The main build aggregate is `nand.o`, enabled by `CONFIG_MTD_RAW_NAND`, with component objects `nand_base.o`, `nand_legacy.o`, `nand_bbt.o`, `nand_timings.o`, `nand_ids.o`, ONFI/JEDEC discovery, and vendor-specific helpers for AMD, ESMT, Hynix, Macronix, Micron, SanDisk, Samsung, and Toshiba. Controller object rules include `ams-delta.o` for `CONFIG_MTD_NAND_AMS_DELTA`, `arasan-nand-controller.o` for `CONFIG_MTD_NAND_ARASAN`, `qcom_nandc.o` for `CONFIG_MTD_NAND_QCOM`, `atmel/` for `CONFIG_MTD_NAND_ATMEL`, and many other SoC controllers.

## Control Flow

Kbuild evaluates each `obj-$(CONFIG_...)` assignment and descends into selected subdirectories. The `nand-objs` list composes the raw NAND core module/built-in object from base, timing, ID, ONFI, JEDEC, and manufacturer helper files. Some drivers use aggregate object names, such as `omap2_nand-objs := omap2.o`.

## Dependencies

The Makefile depends on Kconfig symbols defined in `raw/Kconfig` and nested Kconfig files. Subdirectory dependencies are delegated to their own Makefiles, including Atmel, GPMI, Broadcom, BCM47xx, and Ingenic directories.

## Integration Points

This file is the build-side integration point between configuration and source files. It ensures raw NAND framework objects are linked when `MTD_RAW_NAND` is enabled and controller modules are present only when their symbols are selected.

## Risks

Mismatch between Kconfig symbols and object names causes selected drivers not to build or stale objects to be referenced. The raw NAND core aggregate must include all manufacturer and discovery helpers expected by `nand_base.c`. Subdirectory rules must align with nested Makefiles or recursive builds fail.

## Test/Build Signals

Build signals are visible in `make V=1` output: `nand.o` should include all `nand-objs`, selected controller objects should compile, and selected subdirectories should be entered. Configuration-only tests can compare enabled `CONFIG_MTD_NAND_*` symbols against the object list here.
