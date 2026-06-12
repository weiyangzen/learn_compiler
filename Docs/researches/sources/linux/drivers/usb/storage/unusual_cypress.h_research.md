# Research: sources/linux/drivers/usb/storage/unusual_cypress.h

## Purpose
This header is a conditional unusual-device fragment for Cypress USB/ATA bridge devices with ATACB support. It contributes device-specific usb-storage table rows only when `CONFIG_USB_STORAGE_CYPRESS_ATACB` or its module form is enabled.

## Important APIs/Data Structures
- Uses the externally defined `UNUSUAL_DEV(...)` macro; this file does not define the macro itself.
- Provides three Cypress/Super Top bridge entries using `USB_SC_CYP_ATACB`.
- Each row supplies VID/PID, bcdDevice range, display strings, protocol/transport overrides, optional initializer, and fixed quirk flags.

## Control Flow
There is no executable control flow. At compile time, the surrounding file defines `UNUSUAL_DEV` and includes this header; preprocessor guards decide whether entries are emitted. Runtime behavior is then driven by the generated usb-storage ID table or ignore list.

## Dependencies
- Depends on `CONFIG_USB_STORAGE_CYPRESS_ATACB` or `CONFIG_USB_STORAGE_CYPRESS_ATACB_MODULE` to emit entries.
- Depends on usb-storage protocol constants, transport constants, initializer symbols, and quirk flags named in the entries.
- Depends on the including file to provide a matching `UNUSUAL_DEV` macro definition.

## Integration Points
- `usual-tables.c` includes this header in `ignore_ids[]` so the generic usb-storage driver can decline devices handled by the specialized subdriver.
- Specialized storage drivers can use the same device metadata pattern to bind and run custom transport/protocol code.
- Entry initializers, when present, are compatible with the `struct us_unusual_dev.initFunction` signature in `usb.h`.

## Risks
- Device ID ranges are broad in places; an overly broad range can block generic binding for unrelated firmware revisions.
- Missing Kconfig enablement means the entries disappear entirely.
- Initializer names must resolve only when the matching subdriver is built.
- Because the macro is caller-defined, field order must remain consistent with `usual-tables.c` and usb-storage table generation.

## Test/Build Signals
- Build signal is successful compilation with `CONFIG_USB_STORAGE_CYPRESS_ATACB=y` and `CONFIG_USB_STORAGE_CYPRESS_ATACB=m`, including initializer symbol resolution.
- Runtime signal is that matching devices are ignored by the generic driver and claimed by the intended specialized storage support.
