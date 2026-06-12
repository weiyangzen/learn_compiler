# Research: sources/linux/drivers/usb/storage/sierra_ms.h

## Purpose
This header exposes the Sierra modem mass-storage initialization hook used by usb-storage unusual-device entries. It is intentionally small: it lets code that includes `sierra_ms.h` refer to `sierra_ms_init()` without pulling in the Sierra implementation.

## Important APIs/Data Structures
- `int sierra_ms_init(struct us_data *us)`: initializer prototype for a usb-storage device represented by `struct us_data`.
- Include guard `_SIERRA_MS_H_` prevents duplicate declarations.

## Control Flow
The file has no executable control flow. It participates at compile time by declaring the initializer that can be referenced from unusual-device tables or probe customization.

## Dependencies
- Depends on `struct us_data` being declared before use by including code. In this subset, `usb.c` includes `usb.h` before `sierra_ms.h`, which supplies that declaration.

## Integration Points
- Included by `sources/linux/drivers/usb/storage/usb.c` alongside `option_ms.h` before the unusual-device table is expanded.
- The declared initializer fits the `initFunction` field of `struct us_unusual_dev` from `usb.h`.

## Risks
- A prototype/signature mismatch with the implementation would break builds or cause incorrect table callbacks.
- Since this header only declares a symbol, behavior depends entirely on the external Sierra initializer and unusual-device table references.

## Test/Build Signals
- Build coverage comes from compiling `usb.c` with Sierra mass-storage support enabled and verifying the `sierra_ms_init` reference resolves.
- There is no runtime path in this header to unit test directly.
