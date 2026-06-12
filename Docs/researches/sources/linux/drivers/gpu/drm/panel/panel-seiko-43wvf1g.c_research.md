# Research: sources/linux/drivers/gpu/drm/panel/panel-seiko-43wvf1g.c

## Purpose

This file implements a DRM platform panel driver for the Seiko 43WVF1G DPI panel. It is a simple parallel RGB panel driver with fixed timing data, two power rails, an optional enable GPIO, optional device-tree backlight hookup, and standard DRM panel mode/timing callbacks.

## Important APIs/Data Structures

`struct seiko_panel_desc` describes reusable static panel data: fixed modes, display timings, bits per color, physical size, media bus format, and DRM bus flags. `struct seiko_panel` embeds `struct drm_panel` and stores the selected descriptor, `dvdd` and `avdd` regulators, and the optional enable GPIO. The descriptor instance `seiko_43wvf1g` points to `seiko_43wvf1g_timing`, uses 8 bpc, size 93 mm by 57 mm, bus format `MEDIA_BUS_FMT_RGB888_1X24`, and bus flags for data enable and negative-edge pixel driving.

## Control Flow

Platform probe matches the OF compatible string `sii,43wvf1g`, retrieves the descriptor from match data, and calls `seiko_panel_probe()`. That function allocates a managed DRM panel for `DRM_MODE_CONNECTOR_DPI`, gets `dvdd` and `avdd`, gets optional `enable`, wires an optional backlight through `drm_panel_of_backlight()`, adds the panel, and stores driver data.

Prepare enables `dvdd`, waits 100 ms per the panel datasheet, enables `avdd`, and asserts the enable GPIO. If `avdd` fails, it disables `dvdd`. Unprepare deasserts enable, disables `avdd`, waits 100 ms, and disables `dvdd`. Mode enumeration converts each `display_timing` to a DRM display mode and marks the single timing as preferred. The `get_timings` callback returns the raw timing table for encoders that consume display timings directly.

## Dependencies

This driver uses platform device binding, OF match data, Linux regulators/GPIO/delay, video display timing helpers, media bus format definitions, and DRM panel/mode APIs. Device tree must provide compatible `sii,43wvf1g`, `dvdd` and `avdd` regulators, and may provide an `enable` GPIO and backlight phandle.

## Integration Points

The module registers a `platform_driver` named `seiko_panel`. It integrates with display controllers through `DRM_MODE_CONNECTOR_DPI` and communicates bus information via `connector->display_info`: bpc, width/height, bus format, and bus flags. Backlight is not created by this driver; it is linked from device tree with `drm_panel_of_backlight()`.

## Risks

The power sequence is simple but order-sensitive: `dvdd` must precede `avdd`, and `avdd` is disabled before `dvdd`. There is no explicit `.disable` or `.enable`, so all hardware control happens in prepare/unprepare. The descriptor supports both modes and timings, but this instance uses timings only; future descriptor additions must avoid inconsistent mode/timing combinations. Bus flags must match the connected display controller or the image can be unstable despite successful probing.

## Test/Build Signals

Build should cover the platform driver and media bus format definitions. Runtime signals include successful regulator acquisition, optional GPIO/backlight resolution, one preferred 800x480 mode from the timing, and connector display info showing RGB888 and the expected bus flags. Power-cycle testing should verify the 100 ms delays are sufficient and that repeated prepare/unprepare cycles do not leave rails enabled after failures.
