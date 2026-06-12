# Research: sources/linux/include/uapi/linux/smiapp.h

## Purpose
`smiapp.h` exposes V4L2 test-pattern mode constants for SMIA++/CCS-style camera sensors supported by the SMIAPP driver family.

## Important APIs/Data Structures
The header defines `V4L2_SMIAPP_TEST_PATTERN_MODE_DISABLED`, `SOLID_COLOUR`, `COLOUR_BARS`, `COLOUR_BARS_GREY`, and `PN9`.

## Control Flow
There is no executable flow. Userspace selects a test pattern mode through V4L2 controls, and the camera sensor driver translates the numeric value into sensor register programming.

## Dependencies
The header is self-contained and relies on V4L2 control conventions outside this file.

## Integration Points
Integration points include camera sensor drivers, V4L2 control enumeration, camera test applications, and automated image pipeline validation.

## Risks
The numeric mode values are ABI-visible; changing them would break userspace controls. Hardware may support only a subset, so callers must use V4L2 query controls or handle rejected values.

## Test/Build Signals
Signals include UAPI compilation, V4L2 control enumeration, setting each supported test pattern on hardware or sensor mocks, and image validation that the selected pattern appears on the capture stream.

