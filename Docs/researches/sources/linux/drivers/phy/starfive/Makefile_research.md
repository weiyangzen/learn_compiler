# Research: sources/linux/drivers/phy/starfive/Makefile

## Purpose
This Makefile maps StarFive JH7110 PHY Kconfig symbols to build objects.

## Important APIs/Data Structures
It contains one `obj-*` rule per JH7110 driver: D-PHY RX, D-PHY TX, PCIe/USB3, and USB2.

## Control Flow
There is no runtime flow. Kbuild selects the corresponding object based on the active `CONFIG_PHY_STARFIVE_JH7110_*` values.

## Dependencies
The Makefile depends on symbols from `sources/linux/drivers/phy/starfive/Kconfig` and the parent PHY subsystem build.

## Integration Points
The objects register platform drivers for StarFive JH7110 PHY device tree compatibles.

## Risks
The mapping is straightforward; stale symbol or filename names are the main risk. There are no compound object lists.

## Test/Build Signals
With all StarFive symbols enabled, the directory should build four objects matching the four source files listed in this work item.
