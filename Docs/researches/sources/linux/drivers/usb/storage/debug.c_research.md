# Research: sources/linux/drivers/usb/storage/debug.c

## Purpose
This file provides verbose debug helpers for the USB Mass Storage core when `CONFIG_USB_STORAGE_DEBUG` includes `debug.o` in the build. It prints decoded SCSI command names, raw command bytes, sense key/ASC/ASCQ descriptions, and formatted debug messages tied to the USB device.

## Important APIs/Data Structures
The exported functions are `usb_stor_show_command()`, `usb_stor_show_sense()`, and `usb_stor_dbg()`. `usb_stor_show_command()` maps many SCSI and MMC command opcodes to readable strings and logs up to the first 16 command bytes. `usb_stor_show_sense()` uses SCSI helper formatters to decode sense fields. `usb_stor_dbg()` is a printf-style wrapper around `dev_vprintk_emit()`.

## Control Flow
`usb_stor_show_command()` switches on `srb->cmnd[0]`, selects a command name or an unknown fallback, and emits the command length plus bytes. `usb_stor_show_sense()` resolves strings for sense key and extended sense, applies fallbacks if helpers return null, and logs with or without an ASCQ format string. `usb_stor_dbg()` starts a varargs list, emits at debug log level using the mass-storage USB device, and ends the varargs list.

## Dependencies
The file depends on Linux device logging, CD-ROM command constants, SCSI command and debug helpers, export support, and local `usb.h`/`debug.h` declarations.

## Integration Points
The functions are declared by `debug.h` only when debug is enabled. Many usb-storage paths call `usb_stor_dbg()` or wrap expensive debug-only code in `US_DEBUG()`. `usb_stor_dbg()` is exported GPL so subdriver modules in the USB_STORAGE namespace can use it when built with debug support.

## Risks
This file is only compiled in debug builds, so non-debug configurations rely on header stubs. Command-name coverage is manual and can lag newer SCSI/MMC opcodes. Logging raw command bytes can be noisy, but it is gated by the debug configuration.

## Test/Build Signals
Build signals are successful `CONFIG_USB_STORAGE_DEBUG=y` compilation and absence of references to debug symbols in non-debug builds. Runtime signals are readable command names, decoded sense text, and device-scoped debug output from storage transports.
