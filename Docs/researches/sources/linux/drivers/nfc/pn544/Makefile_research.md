# Research: sources/linux/drivers/nfc/pn544/Makefile

## Purpose
Maps PN544 HCI driver configuration symbols to kernel objects.

## Important APIs/data structures
Object lists are `pn544_i2c-objs = i2c.o` and `pn544_mei-objs = mei.o`. Conditional object inclusion builds `pn544.o` for `CONFIG_NFC_PN544`, `pn544_i2c.o` for I2C, and `pn544_mei.o` for MEI.

## Control flow
There is no runtime flow. Kbuild compiles the common HCI core and selected transport modules.

## Dependencies
Depends on Kconfig symbols from `pn544/Kconfig` and exported symbols between `pn544.c` and transport files.

## Integration points
The I2C and MEI modules call `pn544_hci_probe()`/`pn544_hci_remove()` from the common core.

## Risks
Transport modules rely on common core symbols being available. Kconfig dependency mistakes would surface as unresolved references or missing LLC/PHY support.

## Test/build signals
Build should generate `pn544.o` plus optional `pn544_i2c.o` and `pn544_mei.o` based on selected transport configuration.
