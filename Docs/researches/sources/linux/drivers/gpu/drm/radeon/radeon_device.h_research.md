# Research: sources/linux/drivers/gpu/drm/radeon/radeon_device.h

## Purpose
`radeon_device.h` is a small private header for device-level helpers. In this subset it only exposes virtual-device detection to other Radeon driver files while keeping the implementation in `radeon_device.c`.

## Important APIs and Data Structures
- Include guard: `__RADEON_DEVICE_H__`.
- `bool radeon_device_is_virtual(void);` reports whether the driver is running under a recognized virtual environment on supported builds.
- The header defines no structs, enums, or macros beyond the guard.

## Control Flow
There is no executable control flow in the header. Consumers include it to call `radeon_device_is_virtual()`, whose implementation checks architecture/configuration-specific platform state in `radeon_device.c`.

## Dependencies
This header has no includes of its own. It assumes the including translation unit has a visible declaration for `bool`, which is true in the kernel C environment through common headers.

## Integration Points
`radeon_device.c` includes this header and provides the function definition. Other Radeon files can include it when they need a lightweight device helper without pulling broader driver declarations.

## Risks
The minimal header reduces coupling, but it also relies on includers having already included suitable kernel type definitions. If reused in a new compilation unit without those definitions, the `bool` declaration can fail. Any semantic change to `radeon_device_is_virtual()` remains hidden behind a very broad boolean API.

## Test and Build Signals
Build signal is simple: all translation units including this header should compile without missing `bool` definitions or duplicate declarations. Runtime validation belongs to `radeon_device.c`, especially x86 virtual-device detection paths.
