# Research: sources/linux/drivers/phy/sophgo/Makefile

## Purpose
This Makefile maps the Sophgo USB2 PHY Kconfig symbol to its driver object.

## Important APIs/Data Structures
The single build rule is `obj-$(CONFIG_PHY_SOPHGO_CV1800_USB2) += phy-cv1800-usb2.o`.

## Control Flow
There is no runtime flow. Kbuild includes or modules the object according to the tristate value of `CONFIG_PHY_SOPHGO_CV1800_USB2`.

## Dependencies
It depends on the symbol defined in `sources/linux/drivers/phy/sophgo/Kconfig` and standard Kbuild object selection.

## Integration Points
It is included by the parent PHY subsystem build and produces the platform driver used by Sophgo USB controller nodes.

## Risks
Any symbol or filename mismatch would prevent the driver from building. There are no aggregate objects, so the mapping is simple.

## Test/Build Signals
With `CONFIG_PHY_SOPHGO_CV1800_USB2=m`, the expected module object is `phy-cv1800-usb2.o`.
