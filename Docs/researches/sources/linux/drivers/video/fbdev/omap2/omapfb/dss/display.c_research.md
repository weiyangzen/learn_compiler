# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/display.c

## Purpose
This file implements the OMAP DSS display registry and common display helper functions. It provides default display callbacks, suspend/resume/disable traversal, display registration/unregistration, reference-counted display iteration/search, and conversion between generic `videomode` and OMAP-specific video timings.

## Important APIs/Data Structures
- `panel_list`, `panel_list_mutex`, and `disp_num_counter` maintain the global list of registered displays and assign aliases.
- Default exported callbacks include `omapdss_default_get_resolution()`, `omapdss_default_get_recommended_bpp()`, and `omapdss_default_get_timings()`.
- Lifecycle exports include `omapdss_register_display()`, `omapdss_unregister_display()`, `omap_dss_get_device()`, `omap_dss_put_device()`, `omap_dss_get_next_device()`, and `omap_dss_find_device()`.
- Timing conversion exports include `videomode_to_omap_video_timings()` and `omap_video_timings_to_videomode()`.

## Control Flow
Display registration assigns `displayN` aliases using a DT alias named `display` when present or a monotonically increasing counter otherwise. It optionally reads a DT `label` for the display name, fills missing driver callbacks with defaults, and appends the display to `panel_list` under mutex. Unregistration removes the display from that list.

Iteration is reference-counted. `omap_dss_get_next_device()` locks the list, returns a referenced first display when called with `NULL`, drops the previous display reference on subsequent calls, and returns a referenced next display until the list ends. `omap_dss_find_device()` uses that iterator with a caller-provided match function.

Suspend traversal disables active displays and marks them for activation after resume. Resume traversal reenables those marked displays. Shutdown-style disable traversal disables all active displays. Timing conversion helpers map pixel clock, active area, porch/sync lengths, signal polarities, DE polarity, and pixel-data edge between the generic and OMAP structures.

## Dependencies
- Linux list, mutex, module reference, device reference, platform/OF, and videomode/display flag APIs.
- OMAP DSS public display types, display states, display types, and DSI pixel-size helper.
- Panel/display drivers that call `omapdss_register_display()` and implement optional callbacks.

## Integration Points
- Used by all listed panel drivers to register their `omap_dss_device`.
- Used by `display-sysfs.c` and DSS suspend/resume code to iterate all displays.
- Provides default callbacks installed into panel driver structures when they omit common operations.
- Feeds display name/alias data to sysfs and fbdev selection logic.

## Risks
- The iterator drops the `from` reference while holding the list mutex; callers must follow the expected iteration contract.
- Registration assumes displays are consistently DT or non-DT and either all use aliases or none do, as stated by the source comment.
- `omapdss_default_get_recommended_bpp()` calls `BUG()` on unknown display types.
- Suspend/resume ignores enable/disable return values, so failures are not propagated to the PM caller.
- Default callbacks mutate the driver's function table during registration, which assumes driver structures are writable.

## Test and Build Signals
- Build validation covers exported symbols used by panel drivers and the sysfs compatibility layer.
- Runtime validation should register multiple displays with and without DT aliases/labels, iterate through them, verify module/device reference balancing, and exercise suspend/resume active-state restoration.
- Timing conversion tests should round-trip representative videomodes, including active-low/high syncs, DE polarity, and pixel data edge.
