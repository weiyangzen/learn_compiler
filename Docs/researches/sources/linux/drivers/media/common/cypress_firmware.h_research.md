# Research: sources/linux/drivers/media/common/cypress_firmware.h

## Purpose
This header declares the shared Cypress USB firmware download interface and the record structure used by the loader implementation.

## Important APIs/Data Structures
- `CYPRESS_AN2135`, `CYPRESS_AN2235`, and `CYPRESS_FX2` are loader type IDs.
- `struct hexline` stores one parsed firmware record: length, address, record type, up to 255 data bytes, and checksum byte.
- `cypress_load_firmware()` is declared for consumers.

## Control Flow
There is no runtime flow in the header. It supplies compile-time constants and declarations used by USB media drivers and `cypress_firmware.c`.

## Dependencies
- Uses kernel integer types and forward-visible USB/firmware structs from including translation units.
- Must match the implementation's `cypress[]` array ordering.

## Integration Points
USB device drivers include this header after loading a firmware blob through the kernel firmware API, then pass the USB device, firmware pointer, and controller type to `cypress_load_firmware()`.

## Risks
- The type constants are raw array indices; adding or reordering values requires synchronized implementation changes.
- `struct hexline` is an internal parsing shape exposed by the header, so layout changes can affect any external user that allocates it.
- The declaration does not encode valid controller type range.

## Test/Build Signals
- Build signal: callers must see `struct usb_device` and `struct firmware` declarations through their include order.
- Integration signal: modules using the loader should link against the exported `cypress_load_firmware` symbol.
