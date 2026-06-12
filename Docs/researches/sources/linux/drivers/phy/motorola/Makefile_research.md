# Research: sources/linux/drivers/phy/motorola/Makefile

## Purpose
This Makefile connects Motorola PHY Kconfig symbols to their compiled object files. It is the build-system bridge between configuration choices and the driver sources in this directory.

## Important APIs/Data Structures
The file uses kernel build variables `obj-$(CONFIG_PHY_CPCAP_USB)` and `obj-$(CONFIG_PHY_MAPPHONE_MDM6600)`. These conditionally append `phy-cpcap-usb.o` and `phy-mapphone-mdm6600.o`.

## Control Flow
There is no runtime control flow. During the kernel build, Kbuild expands the `obj-y` or `obj-m` assignments based on each config symbol value and compiles or links the corresponding object.

## Dependencies
The Makefile depends on the symbols declared in `sources/linux/drivers/phy/motorola/Kconfig`. It also depends on the two C files existing at the expected names.

## Integration Points
The directory-level build integrates with the parent PHY subsystem build. The object files register platform drivers through `module_platform_driver()` in their C sources.

## Risks
A symbol/name mismatch here would allow Kconfig to expose an option without actually building the driver. Conversely, adding an object without a matching Kconfig symbol would make dependency management unclear.

## Test/Build Signals
The expected build signal is that enabling `CONFIG_PHY_CPCAP_USB` compiles `phy-cpcap-usb.o`, and enabling `CONFIG_PHY_MAPPHONE_MDM6600` compiles `phy-mapphone-mdm6600.o`. Module builds should produce correspondingly named `.ko` files when the symbols are `m`.
