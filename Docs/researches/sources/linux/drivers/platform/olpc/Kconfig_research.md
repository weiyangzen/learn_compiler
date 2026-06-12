# Research: sources/linux/drivers/platform/olpc/Kconfig

## Purpose
This Kconfig file defines the configuration surface for OLPC platform embedded-controller support, especially the ARM-based XO-1.75 EC driver.

## Important APIs/Data Structures
- `config OLPC_EC` is a hidden boolean that selects `REGULATOR` and builds the generic OLPC EC core.
- `menuconfig OLPC_XO175` gates XO-1.75 platform options and depends on `ARCH_MMP || COMPILE_TEST`.
- `config OLPC_XO175_EC` enables the SPI target EC driver and selects `OLPC_EC`.

## Control Flow
Selecting `OLPC_XO175` opens the nested EC option. Selecting `OLPC_XO175_EC` requires `SPI_SLAVE`, `INPUT`, and `POWER_SUPPLY`, then selects the generic EC core needed by the SPI-backed implementation.

## Dependencies
The file depends on Kconfig symbols for ARM MMP platforms, compile-test builds, SPI target mode, input, power supply, and regulator support.

## Integration Points
The symbols feed `drivers/platform/olpc/Makefile`, which builds `olpc-ec.o` and `olpc-xo175-ec.o`. `OLPC_EC` also exposes generic OLPC EC APIs used by platform and power drivers.

## Risks
The hidden `OLPC_EC` core can be selected without a user-visible prompt, so dependency correctness rests on leaf drivers. `OLPC_XO175_EC` depends on `SPI_SLAVE`; builds without target-mode SPI support cannot enable the platform EC.

## Test/Build Signals
Build signals are `CONFIG_OLPC_EC=y` when selected by the XO-1.75 EC option, and `CONFIG_OLPC_XO175_EC=m/y` causing the SPI EC driver to be compiled through the local Makefile.
