# Research: sources/linux/drivers/media/usb/Makefile

## Purpose
Selects USB media driver subdirectories for kernel build based on Kconfig symbols.

## Important APIs/Data Structures
Uses kbuild `obj-y` for always-descended DVB USB-only directories and `obj-$(CONFIG_...)` for conditionally built driver directories. Comments request alphabetical sorting by directory name or Kconfig name.

## Control Flow
Kbuild descends unconditionally into `b2c2`, `dvb-usb`, `dvb-usb-v2`, `s2255`, `siano`, `ttusb-budget`, and `ttusb-dec` via `obj-y`. It descends into other directories only when their config symbols evaluate to built-in or module, such as `CONFIG_USB_AIRSPY`, `CONFIG_USB_GSPCA`, or `CONFIG_VIDEO_EM28XX`.

## Dependencies
Depends on Kbuild syntax and config symbols defined by the top-level and child USB media Kconfig files.

## Integration Points
Works with `drivers/media/usb/Kconfig`; Kconfig controls symbols and this Makefile maps symbols to directory traversal. The AirSpy entry connects `CONFIG_USB_AIRSPY` to `drivers/media/usb/airspy/`.

## Risks
Sorting comments are easy to violate during edits, creating maintenance friction. A Kconfig symbol without a matching Makefile entry will be configurable but not built; a Makefile entry without reachable Kconfig may never build.

## Test/Build Signals
Build signals are directory traversal under selected configs, especially `CONFIG_USB_AIRSPY=m` producing the AirSpy module path. Static checks can compare Kconfig sources with Makefile entries for missing or stale symbols.
