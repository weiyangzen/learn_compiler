# Research: sources/linux/drivers/usb/class/Makefile

## Purpose
This Makefile maps USB class-driver Kconfig symbols to the object files built under `drivers/usb/class`.

## Important APIs/Data Structures
- `obj-$(CONFIG_USB_ACM) += cdc-acm.o`
- `obj-$(CONFIG_USB_PRINTER) += usblp.o`
- `obj-$(CONFIG_USB_WDM) += cdc-wdm.o`
- `obj-$(CONFIG_USB_TMC) += usbtmc.o`

## Control Flow
There is no runtime control flow. Kbuild expands each `obj-*` line according to the selected Kconfig value and either compiles the object into the kernel, builds it as a module, or omits it.

## Dependencies
- Depends directly on Kconfig symbols from `drivers/usb/class/Kconfig`.
- The object names correspond to source files in the same directory.

## Integration Points
- Connects USB class configuration to actual driver compilation.
- Produces the module names described by Kconfig help: `cdc-acm`, `usblp`, `cdc-wdm`, and `usbtmc`.

## Risks
- A mismatch between Kconfig symbol names and Makefile object names would silently disable expected driver builds.
- Adding a new class option requires updating both Kconfig and this Makefile.

## Test/Build Signals
- Build matrix should verify that enabling each class symbol includes the expected object and that modular builds produce the expected module.
- `CONFIG_USB_TMC` should still be covered even though its source file is outside this work item's report scope.
