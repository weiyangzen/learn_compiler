# Research: sources/linux/drivers/nfc/pn544/Kconfig

## Purpose
Defines configuration options for the PN544 HCI-based NFC driver family. It separates the hidden common HCI core from I2C and MEI physical transports.

## Important APIs/data structures
`CONFIG_NFC_PN544` is a hidden tristate core option selecting `CRC_CCITT`. `CONFIG_NFC_PN544_I2C` depends on `NFC_HCI && I2C && NFC_SHDLC` and selects the core. `CONFIG_NFC_PN544_MEI` depends on `NFC_HCI && NFC_MEI_PHY` and selects the core.

## Control flow
There is no runtime control flow. Selecting a transport causes Kbuild to include the common PN544 core plus the selected physical layer.

## Dependencies
The common driver needs CRC-CCITT for I2C framing/firmware logic. I2C requires SHDLC LLC support; MEI requires the shared NFC MEI PHY.

## Integration points
Consumed by `pn544/Makefile` to build `pn544.o`, `pn544_i2c.o`, and `pn544_mei.o`.

## Risks
Because the core option is hidden, any new physical layer must select it. User-space integration must use the kernel HCI NFC layers rather than NXP libnfc.

## Test/build signals
Expected modules are `pn544_i2c` and `pn544_mei` for transports, with the common `pn544.o` core included when selected.
