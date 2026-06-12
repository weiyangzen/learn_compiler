# Research: sources/linux/drivers/mtd/nand/raw/atmel/Makefile

## Purpose

`raw/atmel/Makefile` defines the Kbuild rules for the Atmel raw NAND controller support directory. It links the controller driver and PMECC helper when `CONFIG_MTD_NAND_ATMEL` is enabled.

## Important APIs/Data Structures

The key build rule is `obj-$(CONFIG_MTD_NAND_ATMEL) += atmel-nand-controller.o atmel-pmecc.o`. The aggregate object definitions map `atmel-nand-controller-objs` to `nand-controller.o` and `atmel-pmecc-objs` to `pmecc.o`.

## Control Flow

Kbuild enters this directory from `raw/Makefile` when the Atmel NAND symbol is selected. It then compiles `nand-controller.c` into the `atmel-nand-controller` object and `pmecc.c` into the `atmel-pmecc` object, using Kbuild's aggregate-object naming convention.

## Dependencies

The Makefile depends on `CONFIG_MTD_NAND_ATMEL`, which is defined in `raw/Kconfig` and selects supporting Atmel SMC and generic allocator infrastructure. Source-level dependencies are owned by `nand-controller.c`, `pmecc.c`, and `pmecc.h`.

## Integration Points

This file connects the top-level raw NAND build to the Atmel subdirectory. It ensures both the controller frontend and PMECC engine support are linked together when Atmel raw NAND support is enabled.

## Risks

If the object aggregate names diverge from source filenames or Kconfig symbols, the Atmel controller can be selected but fail to link. Building both controller and PMECC objects under the same symbol assumes the controller always needs PMECC support available.

## Test/Build Signals

Build signals are Kbuild compiling `nand-controller.o` and `pmecc.o` and producing `atmel-nand-controller.o` and `atmel-pmecc.o` whenever `CONFIG_MTD_NAND_ATMEL` is enabled. A negative signal is an undefined symbol or missing-object error during Atmel NAND builds.
