# Research: sources/linux/drivers/media/usb/siano/Makefile

## Purpose
Kbuild rules for the Siano SMS1xxx USB transport module.

## Important APIs/Data Structures
- `obj-$(CONFIG_SMS_USB_DRV) += smsusb.o` builds the USB driver object.
- `ccflags-y` adds `drivers/media/common/siano` to the include path and propagates extra C flags.

## Control Flow
There is no runtime flow. Kbuild evaluates the object assignment and compiler flags when the Siano USB symbol is enabled.

## Dependencies
Depends on `CONFIG_SMS_USB_DRV` and the common Siano headers outside this directory. The extra include path is required because `smsusb.c` includes `smscoreapi.h`, `sms-cards.h`, and `smsendian.h`.

## Integration Points
Links the USB transport against the Siano MDTV core selected by Kconfig. The include path is the build-time bridge between this USB-specific directory and the shared Siano implementation.

## Risks
Removing or changing `ccflags-y` can break local includes without any source change. The `extra-cflags-*` expansion can alter warnings or feature macros for this object.

## Test/Build Signals
A subtree build with `CONFIG_SMS_USB_DRV=m` should compile `smsusb.o`. Missing common-Siano include errors are the primary signal of Makefile integration drift.
