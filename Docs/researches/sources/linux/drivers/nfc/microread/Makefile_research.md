# Research: sources/linux/drivers/nfc/microread/Makefile

## Purpose
This Makefile builds the Microread NFC HCI core and its I2C/MEI transport modules.

## Important APIs/Data Structures
`microread_i2c-objs = i2c.o` and `microread_mei-objs = mei.o` define module composition. `obj-$(CONFIG_NFC_MICROREAD) += microread.o`, `obj-$(CONFIG_NFC_MICROREAD_I2C) += microread_i2c.o`, and `obj-$(CONFIG_NFC_MICROREAD_MEI) += microread_mei.o` select the core and transport modules.

## Control Flow
There is no runtime flow. Kbuild uses the selected config symbols to compile the shared HCI core and one or both transport modules.

## Dependencies
The file depends on symbols declared in `microread/Kconfig` and Kbuild module naming rules.

## Integration Points
Transport modules link to exported `microread_probe` and `microread_remove` from `microread.o`. The parent NFC Makefile descends into this directory when `CONFIG_NFC_MICROREAD` is enabled.

## Risks
Because the core and transports are separate modules, exported symbols and module load ordering matter. A mismatch between Kconfig help text and module object names would confuse users and packaging.

## Test/Build Signals
Enable I2C and MEI transport combinations as modules and verify `microread.ko`, `microread_i2c.ko`, and `microread_mei.ko` build and resolve exported symbols.
