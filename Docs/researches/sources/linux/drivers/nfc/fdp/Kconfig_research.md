# Research: sources/linux/drivers/nfc/fdp/Kconfig

## Purpose
This file defines configuration symbols for the Intel Fields Peak FDP NFC controller core and its I2C transport.

## Important APIs/Data Structures
`NFC_FDP` is the core NCI driver symbol. It is tristate, depends on `NFC_NCI`, selects `CRC_CCITT`, and builds the `fdp` module. `NFC_FDP_I2C` is the I2C transport symbol; it depends on `NFC_FDP && I2C` and builds `fdp_i2c`.

## Control Flow
There is no runtime flow. Kconfig determines whether the core driver is built and whether the I2C physical layer is additionally built. Selecting the I2C option requires the core option because the transport calls the core `fdp_nci_probe` and `fdp_nci_remove` APIs.

## Dependencies
The core depends on the kernel NCI NFC layer. The I2C transport depends on the I2C subsystem and the core FDP symbol.

## Integration Points
The symbols are consumed by `drivers/nfc/fdp/Makefile`. `fdp.c` implements the NCI core and exports probe/remove; `i2c.c` implements bus probing, IRQ handling, GPIO reset, framing, and calls into the core.

## Risks
If `NFC_FDP_I2C` could be selected without `NFC_FDP`, transport symbols would not link. If the core dependency on `NFC_NCI` is weakened, NCI allocation/registration APIs would be missing at compile time.

## Test/Build Signals
Expected build signals are `fdp.o` for `CONFIG_NFC_FDP` and `fdp_i2c.o` for `CONFIG_NFC_FDP_I2C`. Configuration should hide the I2C option when either FDP core or I2C support is unavailable.
