# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_fb.h

## Purpose
This header declares the OMAP framebuffer API used by mode config, planes, fbdev, and debugfs.

## Important APIs/Data Structures
It forward-declares DRM framebuffer, GEM, file, mode command, plane state, format info, connector, device, seq_file, and `struct omap_overlay_info`. Exported functions cover framebuffer create/init, pin/unpin, scanout update, rotation support query, and framebuffer description.

## Control Flow
There is no executable flow in the header. Typical usage is create/init a framebuffer, pin it before scanout, call update_scanout to fill overlay information, unpin after scanout stops, and optionally describe it in debugfs.

## Dependencies
The header uses forward declarations only, minimizing include coupling. Concrete dependencies are in `omap_fb.c`.

## Integration Points
`omap_drv.c` registers `omap_framebuffer_create()` with DRM mode config, plane code uses scanout helpers, `omap_fbdev.c` uses framebuffer init, and `omap_debugfs.c` uses framebuffer description.

## Risks
Callers must respect pin/unpin lifetime and pass valid OMAP framebuffers created by this implementation. `omap_framebuffer_update_scanout()` assumes plane state and overlay info objects are properly initialized by the caller.

## Test/Build Signals
Build signal is successful inclusion by driver, plane, fbdev, and debugfs code. Runtime signals are inherited from framebuffer creation, scanout, rotation, and debugfs behavior.
