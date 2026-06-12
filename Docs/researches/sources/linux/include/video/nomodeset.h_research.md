# Research: sources/linux/include/video/nomodeset.h

## Purpose
`nomodeset.h` declares the global helper that tells video drivers whether only firmware-provided display drivers should be used.

## Important APIs/Data Structures
The single public API is `bool video_firmware_drivers_only(void);`. There are no data structures or macros beyond the include guard.

## Control Flow
Drivers call `video_firmware_drivers_only()` during probe or mode-setting eligibility checks. A true return value indicates native mode-setting drivers should defer to firmware-style display handling.

## Dependencies
The declaration requires `bool` to be available from the including context. The header itself is licensed MIT and does not include `<linux/types.h>` or `<stdbool.h>`.

## Integration Points
It integrates with framebuffer/DRM/video driver probe paths that honor a no-modeset policy. The implementation is elsewhere; this header is only the shared declaration.

## Risks
Because the function is global policy, ignoring it can make a driver bind when the system requested firmware-only display. Including it without a prior `bool` definition can produce build errors in unusual include contexts.

## Test/Build Signals
Build signals are successful compilation and linkage of drivers calling `video_firmware_drivers_only()`. Runtime signals are probe decisions changing correctly when the platform or command line requests firmware-only video.
