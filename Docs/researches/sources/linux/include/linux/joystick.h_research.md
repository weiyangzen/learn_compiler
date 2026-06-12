# Research: sources/linux/include/linux/joystick.h

## Purpose
`joystick.h` bridges kernel joystick code to the UAPI joystick definitions and selects the correct saved-data layout for the kernel word size.

## Important APIs and Data Structures
The header includes `uapi/linux/joystick.h` and defines `JS_DATA_SAVE_TYPE` as either `JS_DATA_SAVE_TYPE_64` or `JS_DATA_SAVE_TYPE_32` depending on `BITS_PER_LONG`.

## Control Flow
Preprocessor selection is the only control flow. A 64-bit kernel gets the 64-bit save type, a 32-bit kernel gets the 32-bit save type, and any other word size triggers a build error.

## Dependencies
It depends on UAPI joystick constants and the architecture-provided `BITS_PER_LONG` definition.

## Integration Points
Joystick driver internals use the selected save type while preserving compatibility with the UAPI representation. This keeps architecture-specific data layout choices centralized.

## Risks
An unsupported word size fails at compile time. Any mismatch between UAPI constants and the selected kernel type would break saved joystick state interpretation.

## Test/Build Signals
Build coverage on 32-bit and 64-bit architectures is the primary signal. Runtime input subsystem tests or joystick device tests can confirm that state save/restore paths use the expected layout.
