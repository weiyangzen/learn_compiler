# Research: sources/linux/drivers/gpib/ni_usb/Makefile

## Purpose
This Makefile declares the NI USB GPIB driver object for the kernel build.

## Important APIs/data structures
The build rule is `obj-$(CONFIG_GPIB_NI_USB) += ni_usb_gpib.o`, controlled by `CONFIG_GPIB_NI_USB`.

## Control flow
There is no runtime flow. Kbuild includes or omits `ni_usb_gpib.o` according to the configuration symbol.

## Dependencies
The rule depends on the surrounding Kbuild/Kconfig setup and on the presence of `ni_usb_gpib.c` elsewhere in the same directory.

## Integration points
It integrates the NI USB GPIB board driver into the GPIB driver subtree. The actual driver source is not part of this work item, so this report is limited to the build hook.

## Risks
If `CONFIG_GPIB_NI_USB` lacks proper USB/gpib_common dependencies in Kconfig, builds can fail at compile or link time. This Makefile does not encode those dependencies directly.

## Test/build signals
`CONFIG_GPIB_NI_USB=m` should produce `ni_usb_gpib.ko`; built-in configurations should include `ni_usb_gpib.o` in the kernel image.
