# Research: sources/linux/drivers/phy/hisilicon/Makefile

## Purpose
This Makefile maps HiSilicon PHY Kconfig symbols to their corresponding object files.

## Important APIs/Data Structures
The key data is the `obj-$(CONFIG_...)` table: HI6220 USB to `phy-hi6220-usb.o`, HI3660 USB to `phy-hi3660-usb3.o`, HI3670 USB to `phy-hi3670-usb3.o`, HI3670 PCIe to `phy-hi3670-pcie.o`, HiSTB COMBPHY to `phy-histb-combphy.o`, INNO USB2 to `phy-hisi-inno-usb2.o`, and HIX5HD2 SATA to `phy-hix5hd2-sata.o`.

## Control Flow
During kbuild, each enabled Kconfig symbol expands into the object list. Tristate symbols build either into `built-in.a` or as loadable modules depending on the selected value.

## Dependencies
This file depends on the Kconfig symbols declared in the same directory and the presence of matching source files. It does not directly express header or subsystem dependencies.

## Integration Points
It is included by the parent PHY build system and is the link between configuration choices and compiled HiSilicon PHY drivers.

## Risks
A symbol/object mismatch would silently prevent a configured driver from building or build the wrong object. The Makefile includes only source files listed here, so adding a new Kconfig option requires a paired Makefile update.

## Test/Build Signals
Build signals are object inclusion in `make drivers/phy/hisilicon/` or full kernel builds for each enabled symbol. Module builds should produce modules named from the object stems.
