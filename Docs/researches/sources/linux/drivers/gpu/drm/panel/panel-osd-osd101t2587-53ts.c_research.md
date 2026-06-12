# Research: sources/linux/drivers/gpu/drm/panel/panel-osd-osd101t2587-53ts.c

## Purpose
This driver supports the OSD Displays OSD101T2587-53TS 10.1-inch MIPI DSI panel. It is a simple DSI video-mode panel driver with one fixed 1920x1200 mode, one power regulator, backlight lookup, and peripheral on/off calls.

## Important APIs/Data Structures
`struct osd101t2587_panel` embeds the DRM panel and stores the DSI device, power regulator, and default mode pointer. The primary callbacks are `osd101t2587_panel_prepare`, `osd101t2587_panel_enable`, `osd101t2587_panel_disable`, `osd101t2587_panel_unprepare`, and `osd101t2587_panel_get_modes`.

## Control Flow
Probe matches OF data, configures DSI for 4 lanes RGB888 burst video with sync pulse and no EOT packet, allocates the panel, stores the default mode from match data, gets the regulator/backlight in `osd101t2587_panel_add`, adds the panel, and attaches DSI. Prepare enables the regulator. Enable calls `mipi_dsi_turn_on_peripheral`. Disable calls `mipi_dsi_shutdown_peripheral`. Unprepare disables the regulator. Mode enumeration duplicates the default mode and sets physical dimensions.

## Dependencies
The driver depends on DRM panel/mode APIs, MIPI DSI peripheral helper calls, OF matching, regulator, and device-tree backlight parsing.

## Integration Points
The compatible is `osddisplays,osd101t2587-53ts`, with `.data` pointing to `default_mode_osd101t2587`. Integration with a DSI host is through `DRM_MODE_CONNECTOR_DSI` and fixed video-mode flags.

## Risks
There is no explicit reset GPIO or vendor init sequence, so the panel/bridge must tolerate the generic peripheral turn-on/off sequence. `get_modes` does not mark the mode preferred. Power sequencing is minimal and relies on regulator and DSI host behavior.

## Test/Build Signals
Build coverage requires DRM MIPI DSI and regulator support. Runtime signals are DSI attach, regulator enable/disable, successful `mipi_dsi_turn_on_peripheral`, a 1920x1200 mode, and external backlight binding.
