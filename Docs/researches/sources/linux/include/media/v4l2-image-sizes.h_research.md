# Research: sources/linux/include/media/v4l2-image-sizes.h

## Purpose
`v4l2-image-sizes.h` provides named width and height macros for common image sizes used by V4L2 drivers and helper code.

## Important APIs/Data Structures
The header defines pairs such as `CIF_WIDTH/HEIGHT`, `HD_720_WIDTH/HEIGHT`, `HD_1080_WIDTH/HEIGHT`, `QCIF`, `QQCIF`, `QQVGA`, `QVGA`, `SVGA`, `SXGA`, `VGA`, `UXGA`, and `XGA`. There are no functions or structs.

## Control Flow
There is no runtime control flow. Including code uses these constants to initialize or compare dimensions.

## Dependencies
The header has no external includes beyond its guard.

## Integration Points
It can be included by sensor, bridge, codec, or format-enumeration code that wants readable standard-size constants rather than literal dimensions.

## Risks
The definitions are simple macros, so there is no type checking. They encode only dimensions, not aspect ratio semantics, pixel format, timing, cropping, alignment, or scaling constraints.

## Test/Build Signals
Build signal is successful inclusion and macro expansion. Runtime validation should happen in the consuming driver by checking that advertised frame sizes match actual hardware-supported modes.
