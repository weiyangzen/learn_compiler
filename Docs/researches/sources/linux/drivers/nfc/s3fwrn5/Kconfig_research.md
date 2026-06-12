# Research: sources/linux/drivers/nfc/s3fwrn5/Kconfig

## Purpose

This Kconfig fragment defines build-time selection for the Samsung S3FWRN5/S3FWRN82 NFC drivers. It separates the hidden shared core from selectable I2C and UART transports.

## Important APIs/Data Structures

- `config NFC_S3FWRN5` is a hidden tristate core option selected by transports and selects `CRYPTO_LIB_SHA1` for firmware hashing.
- `config NFC_S3FWRN5_I2C` is the user-visible I2C transport option.
- `config NFC_S3FWRN82_UART` is the user-visible serdev UART transport option.
- The dependency clauses enforce `NFC_NCI && I2C` for I2C and `NFC_NCI && SERIAL_DEV_BUS` for UART.

## Control Flow

There is no runtime control flow in this file. At configuration time, selecting either transport enables the shared core through `select NFC_S3FWRN5`. The selected tristate values then drive object inclusion in the local Makefile.

## Dependencies

The fragment depends on the kernel Kconfig system and on symbols supplied by NFC NCI, I2C, serial device bus, and crypto library configuration. It also relies on the parent NFC drivers menu to include this file.

## Integration Points

The I2C option maps to the `s3fwrn5_i2c` module, the UART option maps to `s3fwrn82_uart`, and both pull in the shared `s3fwrn5` module. The dependency on `NFC_NCI` matches the core driver's use of `nci_allocate_device` and related NCI APIs.

## Risks

Because the core option is hidden, missing `select NFC_S3FWRN5` in a future transport would break linkage. The SHA1 dependency is attached to the core, so moving firmware hashing elsewhere would require keeping this symbol aligned. The UART stanza uses spaces differently from nearby entries, which is harmless to Kconfig but easy to disturb in mechanical edits.

## Test/Build Signals

Configuration tests should verify that enabling `NFC_S3FWRN5_I2C=m` builds `s3fwrn5.ko` and `s3fwrn5_i2c.ko`, while enabling `NFC_S3FWRN82_UART=m` builds `s3fwrn5.ko` and `s3fwrn82_uart.ko`. Dependency tests should confirm the options disappear without `NFC_NCI`, I2C, or serial device bus support.
