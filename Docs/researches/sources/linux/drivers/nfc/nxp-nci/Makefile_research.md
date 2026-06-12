# Research: sources/linux/drivers/nfc/nxp-nci/Makefile

## Purpose
Maps NXP NCI Kconfig symbols to kernel objects. It builds the generic core from `core.o` and `firmware.o`, and the I2C transport from `i2c.o`.

## Important APIs/data structures
Object lists are `nxp-nci-objs = core.o firmware.o` and `nxp-nci_i2c-objs = i2c.o`. Conditional object inclusion uses `obj-$(CONFIG_NFC_NXP_NCI)` and `obj-$(CONFIG_NFC_NXP_NCI_I2C)`.

## Control flow
There is no runtime flow. Kbuild combines the core object list into `nxp-nci.o` and builds the transport as `nxp-nci_i2c.o` when selected.

## Dependencies
Depends on Kbuild and the symbols defined in `Kconfig`. The core object link requires symbols shared between `core.c`, `firmware.c`, and `nxp-nci.h`.

## Integration points
The resulting modules export `nxp_nci_probe/remove` for transports and register the I2C driver through `module_i2c_driver()`.

## Risks
Filename/module-name spelling uses hyphen in object targets but help text names modules with underscores, following kernel module naming normalization. Missing `firmware.o` would break `.fw_download` references from `core.c`.

## Test/build signals
Build signals are successful creation of `nxp-nci.o` with both core and firmware code, and optional `nxp-nci_i2c.o` when I2C support is enabled.
