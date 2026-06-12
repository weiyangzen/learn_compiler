# Research: sources/linux/drivers/phy/sunplus/Makefile

## Purpose
This Makefile maps the Sunplus USB PHY Kconfig symbol to its implementation object.

## Important APIs/Data Structures
The single Kbuild rule is `obj-$(CONFIG_PHY_SUNPLUS_USB) += phy-sunplus-usb2.o`.

## Control Flow
There is no runtime flow. Kbuild includes the object according to the tristate configuration value.

## Dependencies
It depends on `CONFIG_PHY_SUNPLUS_USB` from the adjacent Kconfig file and the parent PHY build.

## Integration Points
The built object registers the platform driver for `sunplus,sp7021-usb2-phy`.

## Risks
The mapping is simple; stale names are the main maintenance risk.

## Test/Build Signals
With `CONFIG_PHY_SUNPLUS_USB=m`, the expected module object is `phy-sunplus-usb2.o`.
