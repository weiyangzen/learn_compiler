# Research: sources/linux/drivers/phy/nuvoton/Makefile

## Purpose
This Makefile maps the Nuvoton MA35 USB PHY Kconfig symbol to its driver object.

## Important APIs/Data Structures
The file uses `obj-$(CONFIG_PHY_MA35_USB) += phy-ma35d1-usb2.o`, which is the Kbuild conditional object list for this driver.

## Control Flow
There is no runtime control flow. During compilation, Kbuild includes `phy-ma35d1-usb2.o` when `CONFIG_PHY_MA35_USB` is enabled as built-in or module.

## Dependencies
The Makefile depends on `CONFIG_PHY_MA35_USB` from the local Kconfig and the presence of `phy-ma35d1-usb2.c`.

## Integration Points
It integrates the MA35 USB2 PHY driver with the parent PHY subsystem build. The object then registers its platform driver through `module_platform_driver()`.

## Risks
Object naming or symbol drift would break the connection between the Kconfig option and the compiled driver.

## Test/Build Signals
Enabling `CONFIG_PHY_MA35_USB` should compile the object, while disabling it should omit the object. Module builds should produce the corresponding loadable module.
