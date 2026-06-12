# Research: sources/linux/drivers/nfc/fdp/Makefile

## Purpose
This Makefile builds the Intel FDP NFC core and I2C transport modules.

## Important APIs/Data Structures
`obj-$(CONFIG_NFC_FDP) += fdp.o` builds the core NCI driver. `obj-$(CONFIG_NFC_FDP_I2C) += fdp_i2c.o` builds the transport module, and `fdp_i2c-objs = i2c.o` maps that module name to its source file.

## Control Flow
There is no runtime flow. Kbuild uses the selected symbols to compile the core and optionally link the I2C module object from `i2c.o`.

## Dependencies
This file depends on the symbols declared in `fdp/Kconfig` and on Kbuild module-object naming rules.

## Integration Points
The I2C module depends on exported symbols from `fdp.o`, specifically `fdp_nci_probe` and `fdp_nci_remove`. The parent `drivers/nfc/Makefile` descends into this directory when `CONFIG_NFC_FDP` is enabled.

## Risks
The core and transport are built as separate modules, so exported-symbol availability matters for modular builds. If the object alias `fdp_i2c-objs` is changed incorrectly, the module name promised by Kconfig help will no longer match the built artifact.

## Test/Build Signals
Enable `CONFIG_NFC_FDP=m` and `CONFIG_NFC_FDP_I2C=m` and verify `fdp.ko` and `fdp_i2c.ko` build and link without unresolved symbols.
