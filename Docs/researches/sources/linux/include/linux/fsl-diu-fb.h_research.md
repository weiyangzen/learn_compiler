# Research: sources/linux/include/linux/fsl-diu-fb.h

## Purpose
`fsl-diu-fb.h` defines ioctl contracts and kernel register/descriptor layouts for the Freescale DIU framebuffer driver.

## Important APIs/Data Structures
Userspace-facing structures include `struct mfb_chroma_key` and `struct aoi_display_offset`, with ioctls for chroma key, brightness, alpha, area-of-interest offset, pixel format, and legacy gamma/pixfmt compatibility. Under `__KERNEL__`, `struct diu_ad` describes packed area descriptors in DDR memory, and `struct diu` maps DIU registers. `MFB_MODE0` and `MFB_MODE1` describe supported display modes.

## Control Flow
Userspace controls framebuffer attributes through ioctls; the driver translates them into descriptor fields and DIU register programming.

## Dependencies
It includes `linux/types.h` and uses ioctl encoding macros and endian-specific integer types.

## Integration Points
The Freescale DIU framebuffer driver, userspace framebuffer tools, and platform display setup code share these layouts.

## Risks
Packed hardware structures and endian annotations must match device expectations. Some ioctl numbers intentionally preserve historical mistakes for compatibility.

## Test/Build Signals
Framebuffer driver builds, ioctl ABI tests, mode setup, pixel format changes, alpha/chroma behavior, and old pixfmt ioctl compatibility are relevant signals.
