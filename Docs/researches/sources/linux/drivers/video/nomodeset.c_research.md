# Research: sources/linux/drivers/video/nomodeset.c

## Purpose
This file implements the global `nomodeset` boot-parameter flag for video drivers. It lets other code detect that only firmware/system framebuffer drivers should be used.

## Important APIs/Data Structures
The exported API is `video_firmware_drivers_only()`, which returns the static `video_nomodeset` flag. The boot parser is `disable_modeset()` registered with `__setup("nomodeset", ...)`.

## Control Flow
During early boot parameter parsing, `disable_modeset()` sets `video_nomodeset` to true, prints a warning that only the system framebuffer will be available, and returns 1 to mark the parameter handled. Later, drivers call `video_firmware_drivers_only()` to query the state.

## Dependencies
The file depends on module/export infrastructure, basic Linux types, and `<video/nomodeset.h>` for the public declaration.

## Integration Points
Framebuffer or DRM drivers can use this helper to opt out of hardware modesetting when the user passes `nomodeset`. In this source group, `vt8623fb.c` uses a related fb modesetting-disabled check at module init.

## Risks
The flag is global and irreversible after boot parsing. The warning is generic and does not identify which drivers will decline to load.

## Test/Build Signals
Build signal is `EXPORT_SYMBOL(video_firmware_drivers_only)`. Runtime validation is booting with and without `nomodeset` and checking the exported helper's return value and warning message.
