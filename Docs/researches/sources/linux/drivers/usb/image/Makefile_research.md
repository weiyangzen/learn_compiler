# Research: sources/linux/drivers/usb/image/Makefile

## Purpose
This Makefile maps USB imaging Kconfig symbols to the driver object files built from this directory.

## Important APIs/Data Structures
- `obj-$(CONFIG_USB_MDC800) += mdc800.o` builds the Mustek MDC800 camera driver when the Kconfig symbol is enabled.
- `obj-$(CONFIG_USB_MICROTEK) += microtek.o` builds the Microtek scanner driver when the Kconfig symbol is enabled.

## Control Flow
There is no runtime control flow. Kbuild expands the `obj-*` assignments according to the selected Kconfig values and either links the object into the kernel or builds it as a module.

## Dependencies
- The file depends on `CONFIG_USB_MDC800` and `CONFIG_USB_MICROTEK` being defined by the matching Kconfig file.
- `microtek.o` inherits the Kconfig-level dependency on SCSI through `CONFIG_USB_MICROTEK`.

## Integration Points
- Parent USB Makefiles include this directory when USB imaging support is part of the selected build.
- The generated object/module names match the user-visible module names described in Kconfig help: `mdc800` and `microtek`.

## Risks
- If Kconfig symbols and object names diverge, enabling an option would silently stop building the expected driver.
- The Makefile has no composite object lists, so any future split of a driver into multiple objects would require updating this mapping.

## Test/Build Signals
- `CONFIG_USB_MDC800=m` should produce `mdc800.ko`; `CONFIG_USB_MDC800=y` should include `mdc800.o` in the built-in object path.
- `CONFIG_USB_MICROTEK=m` should produce `microtek.ko`; `CONFIG_USB_MICROTEK=y` should include `microtek.o`.
- A directory build with both symbols disabled should not compile either imaging driver object.
