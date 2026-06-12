# Research: sources/linux/drivers/gpu/drm/sti/sti_plane.c

## Purpose
`sti_plane.c` provides shared helpers for all STi DRM planes: descriptor-to-name conversion, FPS/field-rate accounting, and zpos property attachment.

## Important APIs/Data Structures
Public functions are `sti_plane_to_str()`, `sti_plane_update_fps()`, and `sti_plane_init_property()`. FPS state lives in `struct sti_fps_info` from `sti_plane.h`. Z-order defaults are primary 0, overlay 1, and cursor 7.

## Control Flow
`sti_plane_update_fps()` optionally increments field count, returns early when no new frame is reported, samples current time, and every three seconds formats FPS and field/sec strings from counters and framebuffer metadata. It logs those strings when `fps_info.output` is enabled through debugfs. `sti_plane_init_property()` attaches mutable zpos properties to primary/overlay planes and immutable cursor zpos.

## Dependencies
The file depends on DRM blend/fourcc/framebuffer/GEM DMA declarations, Linux timekeeping, and common STi plane/driver headers.

## Integration Points
GDP, cursor, and HQVDP implementations call `sti_plane_update_fps()` when posting frames or fields. `sti_drv.c` exposes FPS output toggles and strings through debugfs. CRTC/mixer code relies on normalized zpos generated from the zpos properties.

## Risks
FPS formatting reads current plane state and framebuffer metadata, so callers must invoke it when plane state is valid. The code prints FourCC by treating the integer as bytes, which is conventional but endian-sensitive in display. Unsupported descriptors return an unknown string.

## Test/Build Signals
Runtime signals include `fps_get` debugfs showing updated strings, optional DRM logs when `fps_show` bits are enabled, correct zpos ranges in plane properties, and cursor zpos remaining immutable.
