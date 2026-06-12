# Research: sources/linux/include/uapi/linux/arcfb.h

## Purpose
`arcfb.h` defines two framebuffer ioctls for the Arc monochrome LCD framebuffer driver.

## Important APIs/Data Structures
The file exports `FBIO_WAITEVENT`, an ioctl for waiting on framebuffer events, and `FBIO_GETCONTROL2`, an ioctl returning a second control value using `size_t`.

## Control Flow
Userspace opens the framebuffer device, waits for device-specific events with `FBIO_WAITEVENT`, and queries control state with `FBIO_GETCONTROL2` as supported by the driver.

## Dependencies
The header relies on framebuffer ioctl encoding macros being available from the includer; it does not include other headers directly.

## Integration Points
It integrates small LCD userspace utilities with the `arcfb` framebuffer driver.

## Risks
The ABI is tiny and device-specific; callers must know the driver's event semantics. The `size_t` ioctl payload can vary across 32-bit and 64-bit userspace.

## Test/Build Signals
Signals include UAPI inclusion in framebuffer tools, ioctl value checks on each ABI width, and hardware/emulator tests for wait and control query behavior.
