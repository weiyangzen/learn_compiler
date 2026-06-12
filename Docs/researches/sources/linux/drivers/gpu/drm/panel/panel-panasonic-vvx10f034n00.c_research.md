# Research: sources/linux/drivers/gpu/drm/panel/panel-panasonic-vvx10f034n00.c

## Purpose
This driver supports the Panasonic VVX10F034N00 Novatek NT1397-based WUXGA MIPI DSI panel. It exposes a fixed 1920x1200 mode and enforces a minimum power-off interval because the panel has no external reset pin.

## Important APIs/Data Structures
`struct wuxga_nt_panel` stores the DRM panel, DSI device, power regulator, `earliest_wake` timestamp, and mode pointer. `MIN_POFF_MS` defines the required 500 ms off interval. Key callbacks are `wuxga_nt_panel_prepare`, `wuxga_nt_panel_disable`, `wuxga_nt_panel_unprepare`, and `wuxga_nt_panel_get_modes`.

## Control Flow
Probe configures 4-lane RGB888 DSI video mode with HSE, non-continuous clock, and LPM, allocates the panel, stores DSI data, gets regulator/backlight, adds the panel, and attaches DSI. Prepare calculates whether the minimum off time remains, sleeps if needed, enables the regulator, waits 250 ms for command readiness, and turns on the peripheral. Disable shuts down the DSI peripheral. Unprepare disables power and records the earliest future wake time. Remove detaches DSI and removes the panel.

## Dependencies
The file depends on DRM panel/mode APIs, MIPI DSI peripheral helpers, regulator APIs, backlight parsing, and kernel time helpers.

## Integration Points
The OF compatible is `panasonic,vvx10f034n00`. It integrates as a DSI panel with one fixed WUXGA mode and physical size 217x136 mm. Backlight is provided externally through the panel's device tree.

## Risks
The 500 ms minimum off time is critical due to lack of reset; bypassing it may leave the panel in a bad state. Error handling on regulator-enable failure is direct, but turn-on failure disables the regulator without updating `earliest_wake`. The mode is duplicated but not explicitly marked preferred.

## Test/Build Signals
Runtime validation should check enforced re-enable delay, 250 ms post-power delay, DSI peripheral on/off success, fixed 1920x1200 mode publication, and backlight binding. Build requires DRM MIPI DSI and regulator support.
