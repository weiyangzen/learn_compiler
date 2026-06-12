# Research: sources/linux/drivers/phy/st/Makefile

## Purpose
This Makefile maps ST PHY Kconfig options to their implementation objects.

## Important APIs/Data Structures
The Kbuild rules map `CONFIG_PHY_MIPHY28LP`, `CONFIG_PHY_ST_SPEAR1310_MIPHY`, `CONFIG_PHY_ST_SPEAR1340_MIPHY`, `CONFIG_PHY_STIH407_USB`, `CONFIG_PHY_STM32_COMBOPHY`, and `CONFIG_PHY_STM32_USBPHYC` to their corresponding `.o` files.

## Control Flow
There is no runtime flow. Kbuild compiles each object as built-in or module according to the associated tristate symbol.

## Dependencies
It depends on the adjacent ST Kconfig symbols and the parent PHY subsystem Makefile.

## Integration Points
The generated objects register platform drivers for STiH407, SPEAr, and STM32 PHY device tree nodes.

## Risks
Whitespace is inconsistent on a few lines but harmless to Kbuild. Symbol or filename drift would drop a driver from builds.

## Test/Build Signals
Enabling all ST PHY options should compile six objects from this directory: `phy-miphy28lp.o`, `phy-spear1310-miphy.o`, `phy-spear1340-miphy.o`, `phy-stih407-usb.o`, `phy-stm32-combophy.o`, and `phy-stm32-usbphyc.o`.
