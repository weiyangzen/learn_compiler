# Research: sources/linux/drivers/usb/common/common.h

## Purpose
This private header abstracts USB LED trigger initialization for the common USB module.

## Important APIs and Data Structures
It declares `ledtrig_usb_init()` and `ledtrig_usb_exit()` when `CONFIG_USB_LED_TRIG` is enabled. When the option is disabled it provides static inline no-op versions with the same names.

## Control Flow
There is no runtime flow in the header. `common.c` can unconditionally call the two functions during module init and exit, while the header maps those calls either to real LED trigger code or to no-ops.

## Dependencies
The header depends only on the `CONFIG_USB_LED_TRIG` preprocessor symbol and the matching definitions in `led.c` when the option is enabled.

## Integration Points
It is included by `common.c` and forms the compile-time boundary between `usb-common` base code and optional USB LED trigger support.

## Risks
The function declarations must stay synchronized with `led.c`; otherwise enabling LED triggers produces link or prototype warnings. Because disabled builds use no-ops, missing runtime LED behavior can be a configuration issue rather than a code failure.

## Test and Build Signals
Build signals are clean compilation with `USB_LED_TRIG=y` and with it disabled. Runtime signal for enabled builds is registration of `usb-gadget` and `usb-host` LED triggers during common USB initialization.
