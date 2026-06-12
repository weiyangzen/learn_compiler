# Research: sources/linux/drivers/media/usb/hackrf/Makefile

## Purpose
Connects the HackRF Kconfig symbol to the concrete kbuild object for the HackRF USB SDR driver.

## Important APIs/Data Structures
The only kbuild rule is `obj-$(CONFIG_USB_HACKRF) += hackrf.o`. This is the standard kernel pattern for building an object into the kernel when the symbol is `y`, building it as a module when the symbol is `m`, and omitting it when the symbol is unset.

## Control Flow
Kbuild evaluates `CONFIG_USB_HACKRF` and appends `hackrf.o` to the directory object list only when the symbol is enabled. There are no composite object variables, generated files, or conditional helper objects in this Makefile.

## Dependencies
The Makefile depends entirely on `CONFIG_USB_HACKRF`, which is defined in the sibling Kconfig. That symbol carries the V4L2 and videobuf2 configuration requirements for the driver.

## Integration Points
This file is the local build integration point between the HackRF configuration option and the driver source object. The Kconfig help text says the module is called `hackrf`, and this Makefile's `hackrf.o` target is the object that backs that module name.

## Risks
Because the rule names a single object directly, any future split of the driver into multiple source files would require replacing this with a composite object list. A source rename must be reflected here or `CONFIG_USB_HACKRF` builds will fail or silently stop producing the intended module.

## Test/Build Signals
With `CONFIG_USB_HACKRF=m`, kbuild should emit a `hackrf` module. With `CONFIG_USB_HACKRF=y`, `hackrf.o` should be included in the built-in objects for this directory. With the symbol unset, this Makefile should not contribute any objects.
