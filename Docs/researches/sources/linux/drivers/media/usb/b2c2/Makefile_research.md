# Research: sources/linux/drivers/media/usb/b2c2/Makefile

## Purpose
This Makefile builds the B2C2 FlexCop USB bus adapter object and adds the include path for the shared FlexCop common code.

## Important APIs/data structures
`b2c2-flexcop-usb-objs := flexcop-usb.o` defines the module composition. `obj-$(CONFIG_DVB_B2C2_FLEXCOP_USB)` binds the object to the Kconfig symbol. `ccflags-y` adds `drivers/media/common/b2c2/`.

## Control flow
When the Kconfig symbol is enabled, Kbuild compiles `flexcop-usb.c` and links it into the `b2c2-flexcop-usb` module or built-in object.

## Dependencies
The include path is required for `flexcop-common.h` and common FlexCop types/functions used by the USB implementation.

## Integration points
This Makefile is the bridge between the USB-specific directory and shared B2C2 FlexCop infrastructure outside the listed source set.

## Risks
Removing the common include path breaks compilation. Adding more objects would change the module boundary and may duplicate common FlexCop code.

## Test/build signals
Expected build signal is a successful `CONFIG_DVB_B2C2_FLEXCOP_USB=m` module build with resolved references to common FlexCop functions.
