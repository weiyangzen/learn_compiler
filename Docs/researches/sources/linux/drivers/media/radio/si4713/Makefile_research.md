# Research: sources/linux/drivers/media/radio/si4713/Makefile

## Purpose
This Makefile maps Si4713 Kconfig symbols to the three driver objects in the directory: common chip driver, USB wrapper, and platform wrapper.

## Important APIs/Data Structures
There are no C APIs or data structures. The important build variables are `obj-$(CONFIG_I2C_SI4713)`, `obj-$(CONFIG_USB_SI4713)`, and `obj-$(CONFIG_PLATFORM_SI4713)`.

## Control Flow
Kernel build control is declarative. If a config symbol is built-in or modular, the matching object is added to the directory's build list. The common `si4713.o` object is selected by both wrapper Kconfig entries.

## Dependencies
This file depends on the Kbuild infrastructure and the config symbols defined in the sibling `Kconfig`.

## Integration Points
The object names align with module names described in Kconfig and with the source files `si4713.c`, `radio-usb-si4713.c`, and `radio-platform-si4713.c`.

## Risks
The main risk is build drift if source filenames or Kconfig symbols change without matching updates here. Since the file is small, errors would show up as missing module/object builds.

## Test/Build Signals
`CONFIG_I2C_SI4713=m` should produce `si4713.ko`; `CONFIG_USB_SI4713=m` should produce `radio-usb-si4713.ko`; `CONFIG_PLATFORM_SI4713=m` should produce `radio-platform-si4713.ko`.
