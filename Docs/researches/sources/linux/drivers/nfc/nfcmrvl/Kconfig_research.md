# Research: sources/linux/drivers/nfc/nfcmrvl/Kconfig

## Purpose
This file defines configuration symbols for the Marvell NFC NCI core and its USB, UART, I2C, and SPI transports.

## Important APIs/Data Structures
`NFC_MRVL` is the hidden core symbol for Marvell NFC 8897 support. Visible transport symbols are `NFC_MRVL_USB`, `NFC_MRVL_UART`, `NFC_MRVL_I2C`, and `NFC_MRVL_SPI`. USB and UART depend on `NFC_NCI` plus their bus/protocol layer and select the core. I2C and SPI depend on `NFC_MRVL` plus their bus-specific support.

## Control Flow
There is no runtime control flow. Kconfig selection determines which transport modules and the shared Marvell core are compiled.

## Dependencies
Transport dependencies are `USB`, `NFC_NCI_UART`, `I2C`, and `NFC_NCI_SPI`, with the common NCI layer required either directly or through the selected core path.

## Integration Points
The symbols map directly to `nfcmrvl/Makefile` targets: core `nfcmrvl.o` plus `nfcmrvl_usb.o`, `nfcmrvl_uart.o`, `nfcmrvl_i2c.o`, and `nfcmrvl_spi.o`.

## Risks
The I2C and SPI symbols depend on `NFC_MRVL` instead of selecting it, unlike USB and UART. That means users must have the core enabled for those options to appear/build. Dependency drift can create confusing menu behavior or unresolved transport/core symbols.

## Test/Build Signals
Configuration tests should cover each transport as built-in and module, confirm core selection/visibility behavior, and verify the promised Marvell 8897 transport modules are built only when bus dependencies are available.
