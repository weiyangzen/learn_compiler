# Research: sources/linux/drivers/phy/ralink/Makefile

## Purpose
This Makefile maps Ralink PHY Kconfig symbols to object files. It is the build integration point for the two drivers in this directory.

## Important APIs/Data Structures
- `obj-$(CONFIG_PHY_MT7621_PCI) += phy-mt7621-pci.o`
- `obj-$(CONFIG_PHY_RALINK_USB) += phy-ralink-usb.o`

## Control Flow
There is no runtime control flow. During kernel build, kbuild includes the object file for each enabled config symbol. Built-in versus module behavior follows the symbol value.

## Dependencies
- Depends on symbols declared in `sources/linux/drivers/phy/ralink/Kconfig`.
- The object files depend on generic PHY, regmap/syscon, reset, clock, and platform APIs as used by their C sources.

## Integration Points
- Connects `PHY_MT7621_PCI` to `phy-mt7621-pci.c`.
- Connects `PHY_RALINK_USB` to `phy-ralink-usb.c`.
- Participates in the parent PHY Makefile build traversal.

## Risks
- Any Kconfig symbol rename must be reflected here or the driver will stop building.
- This file does not express ordering dependencies; driver init style in the C files must handle registration timing.

## Test/Build Signals
- Build signal: `CONFIG_PHY_MT7621_PCI=y/m` should produce `phy-mt7621-pci.o`.
- Build signal: `CONFIG_PHY_RALINK_USB=y/m` should produce `phy-ralink-usb.o`.
- Clean build output should show no unexpected object omission when configs are enabled.
