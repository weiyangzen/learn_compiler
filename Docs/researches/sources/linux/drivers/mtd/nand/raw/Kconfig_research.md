# Research: sources/linux/drivers/mtd/nand/raw/Kconfig

## Purpose

`raw/Kconfig` defines the configuration menu for raw/parallel NAND support and all raw NAND controller drivers in this subtree. It selects the NAND core and ECC infrastructure for `MTD_RAW_NAND`, exposes controller-specific symbols, and records architecture, I/O, DMA, clock, ECC, MFD, PCI, and compile-test dependencies.

## Important APIs/Data Structures

The primary symbol is `MTD_RAW_NAND`, a tristate menuconfig selecting `MTD_NAND_CORE` and `MTD_NAND_ECC`. Controller symbols include `MTD_NAND_AMS_DELTA`, `MTD_NAND_ATMEL`, `MTD_NAND_QCOM`, `MTD_NAND_ARASAN`, `MTD_NAND_OMAP2`, `MTD_NAND_DENALI_*`, `MTD_NAND_GPMI_NAND`, `MTD_NAND_BRCMNAND` via sourced Kconfig, and many SoC-specific drivers. Helper symbols include `MTD_NAND_DENALI`, `MTD_NAND_OMAP_BCH`, `MTD_NAND_OMAP_BCH_BUILD`, and `MTD_SM_COMMON`.

## Control Flow

Kconfig evaluation first enables the raw NAND menu only when `MTD_RAW_NAND` is selected. Within that scope, each controller symbol becomes visible or selectable according to architecture and feature dependencies. Some symbols select supporting libraries such as BCH, Reed-Solomon, generic allocators, MFD syscon, or SoC bus drivers. The file also sources nested controller Kconfig files for Broadcom and Ingenic families.

## Dependencies

Dependencies are expressed declaratively through `depends on`, `select`, `default`, `def_tristate`, and `source`. Common dependency classes are `HAS_IOMEM`, `HAS_DMA`, `OF`, `PCI`, architecture symbols, SoC bus controller symbols, DMA provider symbols, and `COMPILE_TEST`.

## Integration Points

The symbols in this file drive object selection in `raw/Makefile` and nested Makefiles such as `raw/atmel/Makefile`. They also determine which driver modules are visible in kernel configuration tools and which helper libraries are built for selected controllers.

## Risks

Incorrect dependencies can expose drivers on platforms lacking required I/O, DMA, clock, or bus support, producing build failures or broken probe paths. Missing `select` statements can omit ECC or helper libraries needed by a driver. Overly narrow architecture dependencies reduce compile coverage, while overly broad ones can hide real platform assumptions behind `COMPILE_TEST`.

## Test/Build Signals

Build signals include `olddefconfig`/menuconfig visibility matching intended platforms, all selected drivers appearing in `raw/Makefile` object lists, and successful compile-test builds for symbols that permit `COMPILE_TEST`. Runtime signals are indirect: only drivers whose Kconfig dependencies match available hardware and framework support should probe.
