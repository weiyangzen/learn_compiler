# Research: sources/linux/include/uapi/linux/radeonfb.h

## Purpose
Defines legacy Radeon framebuffer ioctls for querying and setting display mirroring.

## Important APIs/Data Structures
Exports `FBIO_RADEON_GET_MIRROR` and `FBIO_RADEON_SET_MIRROR`, both using ioctl magic `@` and a `size_t` payload.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 2 ioctl-style command encodings. Representative structs: none found in this header. Representative enums: none found in this header. Representative macros: `__LINUX_RADEONFB_H__`, `ATY_RADEON_LCD_ON`, `ATY_RADEON_CRT_ON`, `FBIO_RADEON_GET_MIRROR`, `FBIO_RADEON_SET_MIRROR`.

## Control Flow
Userspace opens the radeon framebuffer device, queries mirror state, and can request a new mirror mode through the set ioctl.

## Dependencies
Includes `linux/types.h` and `linux/ioctl.h`. Direct includes: `asm/ioctl.h`, `linux/types.h`. Include guard: `__LINUX_RADEONFB_H__`. Representative ioctl commands: `FBIO_RADEON_GET_MIRROR`, `FBIO_RADEON_SET_MIRROR`.

## Integration Points
Used by legacy framebuffer utilities and the old radeonfb driver path.

## Risks
The use of `size_t` in ioctl encoding can have word-size compatibility implications. This is legacy ABI, so command numbers must remain fixed even if the driver path is uncommon.

## Test/Build Signals
Signals include radeonfb build coverage, userspace compile tests, ioctl number checks, and compatibility smoke tests on systems or emulation that expose radeonfb.
