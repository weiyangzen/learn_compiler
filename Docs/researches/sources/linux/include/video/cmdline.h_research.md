# Research: sources/linux/include/video/cmdline.h

## Purpose
This header declares helper APIs for retrieving video options from kernel command line or device-tree related sources.

## Important APIs/Data Structures
The key API is `__video_get_options(const char *name, const char **option, bool is_of)`. Depending on configuration, callers use the video option helper path to extract named display options.

## Control Flow
Video drivers call the helper with a driver/display name; the helper searches configured option sources and returns a matching option string if present.

## Dependencies
It includes `<linux/kconfig.h>` and `<linux/types.h>` for configuration checks and `bool`.

## Integration Points
It integrates with framebuffer/video drivers that support `video=` boot options or Open Firmware display option aliases.

## Risks
Option string lifetime and parsing are delegated to callers. Name matching must remain compatible with existing boot parameters.

## Test/Build Signals
Signals include successful video driver builds and expected `video=<name>:<opts>` boot option parsing in framebuffer mode setup.
