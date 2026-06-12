# Research: sources/linux/drivers/nfc/s3fwrn5/Makefile

## Purpose

This Makefile wires the Samsung S3FWRN5 NFC core and its I2C/UART transport modules into the kernel build.

## Important APIs/Data Structures

- `s3fwrn5-objs` links `core.o`, `firmware.o`, `nci.o`, and `phy_common.o` into the shared core module.
- `s3fwrn5_i2c-objs` links the I2C transport from `i2c.o`.
- `s3fwrn82_uart-objs` links the UART transport from `uart.o`.
- `obj-$(CONFIG_...)` lines connect the Kconfig symbols to module or built-in object inclusion.

## Control Flow

There is no runtime control flow. During kbuild evaluation, enabled Kconfig symbols add the corresponding composite objects to `obj-y` or `obj-m`. The core can be built independently as a dependency of either transport.

## Dependencies

The file depends on Kbuild composite-object syntax and on the Kconfig symbols from the same directory. The source grouping mirrors link-time dependencies: transport modules call exported symbols from the core module.

## Integration Points

`CONFIG_NFC_S3FWRN5` produces the shared `s3fwrn5` object that exports probe/remove/frame helpers. `CONFIG_NFC_S3FWRN5_I2C` and `CONFIG_NFC_S3FWRN82_UART` produce bus-specific modules that register with I2C or serdev and then call the shared core.

## Risks

If source files are moved between the core and transports without updating these object lists, modules may fail to link or may miss exported helpers. The module names differ slightly from chip names (`s3fwrn82_uart` for UART), so Kconfig help and Makefile names must stay synchronized.

## Test/Build Signals

A build with I2C enabled should compile `core.c`, `firmware.c`, `nci.c`, `phy_common.c`, and `i2c.c`. A build with UART enabled should compile the same core files plus `uart.c`. Link errors involving `s3fwrn5_probe`, `s3fwrn5_remove`, or PHY helpers point directly at this Makefile/core split.
