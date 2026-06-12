# Research: sources/linux/include/video/omapfb_dss.h

## Purpose
`omapfb_dss.h` defines the legacy OMAP Display Subsystem fbdev-facing API. It models display outputs, panels, overlay planes, overlay managers, timings, DSI configuration, writeback, bus-specific operation tables, registration functions, ISR hooks, and fallback stubs when `CONFIG_FB_OMAP2` is disabled.

## Important APIs/Data Structures
The header defines DISPC IRQ bits, display/output/plane/channel/color/rotation/capability enums, DSI transaction mode and timing/config structs, `struct omap_video_timings`, TV timing externs, CPR coefficients, `struct omap_overlay_info`, `struct omap_overlay`, `struct omap_overlay_manager_info`, `struct omap_overlay_manager`, DSI pin config, writeback info, operation tables for DPI/SDI/DVI/ATV/HDMI/DSI, `struct omap_dss_device`, and `struct omap_dss_driver`. Public functions register drivers/displays/outputs, iterate/find devices, convert videomodes, query DSS feature counts/modes, bind outputs to devices, find managers, get defaults, register/unregister DISPC ISRs, and initialize compatibility support.

## Control Flow
Display drivers register an `omap_dss_driver`; display/output objects are registered separately and connected through output/device relationships. Overlay clients configure `omap_overlay_info`, attach overlays to managers, set manager info, apply settings, and wait for GO or VSYNC. Bus-specific code calls through the operation table matching the display type to connect, enable, set/check timings, transfer DSI data, read EDID, or configure HDMI infoframes. ISR users register callbacks with a DISPC interrupt mask.

## Dependencies
The header includes list, kobject, device, interrupt, OMAP DSS platform data, and `video/videomode.h`. It forward-declares audio/infoframe types and relies on `CONFIG_FB_OMAP2` to choose real declarations versus stubs.

## Integration Points
It integrates fbdev/display drivers with OMAP DSS overlay managers, DISPC interrupts, DSI/DPI/HDMI/TV outputs, device-tree output lookup, videomode conversion, panel drivers, and writeback paths. `for_each_dss_dev()` wraps device iteration through `omap_dss_get_next_device()`.

## Risks
Several callbacks are documented as non-blocking while others may block; calling blocking hooks from interrupt context can deadlock. The disabled-configuration stubs often return success-like values (`0`) or `NULL`, so callers must be robust in non-OMAP builds. The object graph has multiple links (`src`, `dst`, `manager`, `output`) and incorrect connection state can make `omapdss_device_is_connected()` or enable paths misleading.

## Test/Build Signals
Build signals include both `CONFIG_FB_OMAP2=y` and disabled configurations compiling users of the API. Runtime signals include successful display/driver registration, output binding, overlay manager apply/wait behavior, DSI command/video paths, EDID detection for HDMI/DVI, DISPC ISR delivery, and correct videomode/timing conversion.
