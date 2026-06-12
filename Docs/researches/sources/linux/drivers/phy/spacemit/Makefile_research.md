# Research: sources/linux/drivers/phy/spacemit/Makefile

## Purpose
This Makefile maps SpacemiT K1 PHY configuration symbols to their C objects.

## Important APIs/Data Structures
It defines two Kbuild object rules: `CONFIG_PHY_SPACEMIT_K1_PCIE` builds `phy-k1-pcie.o`, and `CONFIG_PHY_SPACEMIT_K1_USB2` builds `phy-k1-usb2.o`.

## Control Flow
There is no runtime flow. Kbuild expands the `obj-*` assignments based on the active kernel configuration.

## Dependencies
The Makefile depends on the adjacent Kconfig symbols and parent PHY subsystem build inclusion.

## Integration Points
The resulting objects register platform drivers for K1 PCIe/USB3 combo PHY and K1 USB2 PHY device tree nodes.

## Risks
There are no compound objects or conditional subparts, so risks are limited to stale symbol or file names.

## Test/Build Signals
With both Kconfig options enabled, the build should compile exactly `phy-k1-pcie.o` and `phy-k1-usb2.o` from this directory.
