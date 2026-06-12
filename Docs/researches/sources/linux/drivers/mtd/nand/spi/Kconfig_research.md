# Research: sources/linux/drivers/mtd/nand/spi/Kconfig

## Purpose

This Kconfig fragment exposes the SPI-NAND framework as `CONFIG_MTD_SPI_NAND`. It controls whether the SPI-NAND core and all compiled-in manufacturer tables in this directory are built.

## Important APIs/Data Structures

- `menuconfig MTD_SPI_NAND` is a tristate option named "SPI NAND device Support".
- The option selects `MTD_NAND_CORE`, `MTD_NAND_ECC`, and `SPI_MEM`.
- It depends on `SPI_MASTER`, making SPI controller support mandatory before SPI-NAND can be enabled.

## Control Flow

Kconfig evaluation presents this option under the surrounding MTD/NAND menu. If enabled as built-in or module, it pulls in the generic NAND core, NAND ECC support, and SPI memory operation framework. The corresponding Makefile then builds `spinand.o` from `core.o`, `otp.o`, and manufacturer support objects.

## Dependencies

The dependency chain reflects the runtime architecture: SPI-NAND requires SPI master support, uses the SPI MEM API for command execution/direct mapping, and registers as a NAND/MTD device through the NAND core and ECC abstractions.

## Integration Points

This file integrates menu selection with `drivers/mtd/nand/spi/Makefile`. It is also the user-visible configuration gate for device-tree compatible `spi-nand` devices handled by the SPI MEM driver in `core.c`.

## Risks

Because manufacturer files are not individually configurable in this directory, enabling `MTD_SPI_NAND` builds the whole supported chip table set. Disabling `SPI_MASTER` hides the option even if MTD and NAND support are otherwise enabled. Any missing `select` here can surface later as undefined symbols from `core.c` or `otp.c`.

## Test/Build Signals

Build signals are `CONFIG_MTD_SPI_NAND=y` or `m` producing `spinand.o` and pulling in `MTD_NAND_CORE`, `MTD_NAND_ECC`, and `SPI_MEM`. Configuration tests should verify that the option is unavailable without `SPI_MASTER` and that module builds export a loadable SPI-NAND framework.
