# Research: sources/linux/drivers/gpu/drm/panel/panel-raydium-rm67200.c

## Purpose
This driver supports RM67200-equipped MIPI DSI panels, currently the Wanchanglong W552793BAA. It provides a descriptor-driven fixed mode, regulator list, reset sequencing, vendor setup commands, external backlight binding, and DSI video output.

## Important APIs/Data Structures
`struct raydium_rm67200_panel_info` stores the fixed `drm_display_mode`, regulator descriptors, regulator count, and setup callback. `struct raydium_rm67200` stores the DRM panel, matched panel info, DSI device, optional reset GPIO, and runtime supply array. `raydium_rm67200_write` emits two-byte generic DSI writes, and `w552793baa_setup` contains the long vendor command stream.

## Control Flow
Probe allocates the DSI panel, reads match data with `device_get_match_data`, gets descriptor-provided regulators, obtains optional reset GPIO, configures DSI as 4-lane RGB888 burst video with LPM, resolves backlight, adds the panel, and attaches DSI. Prepare enables supplies, runs reset, waits, calls the panel setup callback, exits sleep, waits 120 ms, turns display on, and waits 30 ms. Disable sends display-off and sleep. Unprepare asserts reset, disables supplies, and waits.

## Dependencies
The driver depends on DRM panel/probe helper APIs, MIPI DSI multi-context generic/DCS helpers, regulator bulk const APIs, optional GPIO, device property match data, and `drm_panel_of_backlight`.

## Integration Points
The compatible `wanchanglong,w552793baa` maps to `w552793baa_info`, which defines a 1080x1920 fixed mode, four supplies (`vdd`, `iovcc`, `vsp`, `vsn`), and the setup callback. Modes are returned through `drm_connector_helper_get_modes_fixed`.

## Risks
The setup function is a very large raw command stream; accidental ordering changes are high risk. `raydium_rm67200_prepare` returns 0 without checking `mctx.accum_err`, so DSI setup failures may not propagate. Optional reset handling still unconditionally asserts reset in unprepare, so a missing reset GPIO would need care.

## Test/Build Signals
Build requires DRM MIPI DSI, regulator bulk, and GPIO support. Runtime signals include all four supplies present, DSI attach, fixed 1080x1920 mode, external backlight binding, and vendor setup command success if additional instrumentation is added.
