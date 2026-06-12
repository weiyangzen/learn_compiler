# Research: sources/linux/drivers/usb/storage/debug.h

## Purpose
This header defines the conditional debug interface for USB Mass Storage. It lets storage code call debug helpers in verbose builds while compiling those calls away in normal builds.

## Important APIs/Data Structures
When `CONFIG_USB_STORAGE_DEBUG` is enabled, the header declares `usb_stor_show_command()`, `usb_stor_show_sense()`, and printf-annotated `usb_stor_dbg()`. It also defines `US_DEBUG(x)` to execute its argument.

When debug is disabled, the header provides an inline no-op `_usb_stor_dbg()` and defines `usb_stor_dbg(us, fmt, ...)` inside a `do { if (0) ... } while (0)` wrapper, preserving format checking while eliminating runtime work. `US_DEBUG(x)` expands to nothing.

## Control Flow
The control flow is preprocessor-driven. Debug-enabled builds call real logging functions in `debug.c`; non-debug builds compile calls out while keeping type and format visibility for the compiler.

## Dependencies
The header depends only on `<linux/kernel.h>` for annotations and basic kernel support. The declared functions refer to `struct us_data` and `struct scsi_cmnd`, which are provided by including translation units.

## Integration Points
This header is included by usb-storage core and subdriver files that need debug logging. It is paired with `Makefile` logic that adds `debug.o` to `usb-storage-y` only under `CONFIG_USB_STORAGE_DEBUG`.

## Risks
Callers must not rely on side effects inside `US_DEBUG()` expressions because they disappear in non-debug builds. Forward-declared structure use means include ordering must still provide complete definitions where fields are accessed outside this header. Format-string checking depends on the inline no-op remaining reachable to the compiler.

## Test/Build Signals
The key build signals are clean compilation with `CONFIG_USB_STORAGE_DEBUG` both enabled and disabled. In debug builds, linked references should resolve to `debug.c`; in non-debug builds, no debug object is required and debug calls must not produce undefined symbols.
