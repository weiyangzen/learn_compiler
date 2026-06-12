# Research: sources/linux/drivers/nfc/nfcmrvl/Makefile

## Purpose
This Makefile builds the Marvell NFC NCI core and its transport modules.

## Important APIs/Data Structures
`nfcmrvl-y += main.o fw_dnld.o` composes the shared core module. `nfcmrvl_usb-y`, `nfcmrvl_uart-y`, `nfcmrvl_i2c-y`, and `nfcmrvl_spi-y` map transport modules to `usb.o`, `uart.o`, `i2c.o`, and `spi.o`. `obj-$(CONFIG_...)` entries select the core and each transport.

## Control Flow
There is no runtime flow. Kbuild evaluates the config symbols and builds the shared core plus enabled transports.

## Dependencies
The file depends on `nfcmrvl/Kconfig` symbols and Kbuild composite-object conventions.

## Integration Points
The top-level NFC Makefile descends into this directory when `CONFIG_NFC_MRVL` is enabled. Transport modules rely on the shared core object built from `main.o` and firmware-download support in `fw_dnld.o`.

## Risks
Core/transport separation means modular builds must preserve exported symbols and load ordering. If a transport object name or config symbol changes without matching Kconfig updates, the corresponding module can disappear silently.

## Test/Build Signals
Enable the core and each transport symbol to verify expected modules: `nfcmrvl.ko`, `nfcmrvl_usb.ko`, `nfcmrvl_uart.ko`, `nfcmrvl_i2c.ko`, and `nfcmrvl_spi.ko`. Link checks should cover firmware-download object inclusion in the core.
