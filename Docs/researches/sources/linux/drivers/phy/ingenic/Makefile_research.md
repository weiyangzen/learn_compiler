# Research: sources/linux/drivers/phy/ingenic/Makefile

## Purpose
This Makefile maps the Ingenic USB PHY Kconfig symbol to its object file.

## Important APIs/Data Structures
The single mapping is `obj-$(CONFIG_PHY_INGENIC_USB) += phy-ingenic-usb.o`.

## Control Flow
During kbuild, enabling `PHY_INGENIC_USB` includes `phy-ingenic-usb.o` in either built-in or module output depending on the tristate value.

## Dependencies
The Makefile depends on the Kconfig symbol and the presence of `phy-ingenic-usb.c`.

## Integration Points
It connects Ingenic PHY configuration to the parent PHY build system.

## Risks
Any rename of the source file or Kconfig symbol must update this line. No other Ingenic PHY objects are built from this directory.

## Test/Build Signals
Build verification is straightforward: enabling `CONFIG_PHY_INGENIC_USB` should compile `drivers/phy/ingenic/phy-ingenic-usb.o`.
