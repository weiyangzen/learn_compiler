# Research: sources/linux/drivers/phy/marvell/Makefile

## Purpose
This Makefile maps Marvell PHY configuration symbols to object files.

## Important APIs/Data Structures
Important mappings for this work item are `ARMADA375_USBCLUSTER_PHY` to `phy-armada375-usb2.o` and `PHY_MVEBU_A38X_COMPHY` to `phy-armada38x-comphy.o`. The file also maps Berlin, MMP3, MVEBU A3700/CP110, MVEBU SATA, and PXA PHY symbols to their objects.

## Control Flow
Kbuild evaluates each `obj-$(CONFIG_...)` expression and includes enabled objects in built-in or module outputs according to the symbol type.

## Dependencies
The Makefile depends on the Kconfig symbols in the Marvell directory and matching source file names. It does not directly encode platform dependencies.

## Integration Points
It connects Marvell PHY Kconfig selections to the parent PHY build system and resulting driver modules/built-ins.

## Risks
The directory contains many platform-specific drivers; symbol/object drift can break individual platforms without affecting others. Renames require synchronized updates in Kconfig and Makefile.

## Test/Build Signals
Build signals are successful object compilation for each enabled symbol, especially `phy-armada375-usb2.o` and `phy-armada38x-comphy.o` for the listed source files.
