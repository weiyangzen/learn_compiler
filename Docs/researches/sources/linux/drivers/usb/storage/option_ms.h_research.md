# Research: sources/linux/drivers/usb/storage/option_ms.h

## Purpose
`option_ms.h` is the public local header for the Option ZeroCD helper. It exposes the init function used by usb-storage unusual-device entries or related source files.

## Important APIs/Data Structures
- The header guard is `_OPTION_MS_H_`.
- The only declared API is `extern int option_ms_init(struct us_data *us);`.
- No data structures, constants, or inline helpers are defined here.

## Control Flow
- The header has no runtime control flow.
- Its only role is compile-time linkage between code that references `option_ms_init()` and the implementation in `option_ms.c`.

## Dependencies
- Depends on `struct us_data` being visible to translation units including this header, normally through usb-storage headers included before or around it.
- It is paired directly with `option_ms.c`.

## Integration Points
- Provides the function prototype needed for unusual-device init hook wiring.
- Keeps the Option mode-switch helper separate from general usb-storage protocol code.

## Risks
- Because the header does not forward-declare `struct us_data`, include ordering matters unless the including file has already declared it.
- Any signature change in `option_ms.c` must be mirrored here or callers will build incorrectly.

## Test/Build Signals
- Successful build confirms that `struct us_data` is in scope wherever this header is included.
- Link success confirms that `option_ms_init()` is defined exactly once by `option_ms.c`.
