# Research: sources/linux/include/uapi/linux/matroxfb.h

## Purpose
This header defines Matrox framebuffer-specific ioctl payloads and command numbers for controlling legacy Matrox graphics hardware features.

## Important APIs/data structures
- The header exposes small structs and ioctl constants for Matrox framebuffer controls, including output/monitor or connection settings as supported by the legacy driver.
- Numeric ioctl values form the userspace ABI for `matroxfb` device nodes.

## Control flow
Userspace opens the framebuffer device and issues Matrox-specific ioctls with the defined payloads to query or adjust driver-specific state beyond generic framebuffer ioctls.

## Dependencies
The header relies on Linux ioctl/UAPI conventions and is consumed alongside generic framebuffer headers.

## Integration points
It integrates with the `matroxfb` kernel driver, framebuffer utilities, and legacy display configuration tools.

## Risks
This is hardware- and driver-specific legacy ABI. Struct layout and ioctl numbers must remain stable even if modern users are rare. Callers should expect commands to fail on non-Matrox framebuffer devices.

## Test/build signals
Signals include UAPI compile checks, ioctl number regression tests, and driver/hardware or emulated smoke tests where Matrox framebuffer support is available.
