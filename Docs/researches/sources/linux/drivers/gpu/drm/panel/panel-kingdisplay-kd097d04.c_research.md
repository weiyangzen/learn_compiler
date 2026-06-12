# Research: sources/linux/drivers/gpu/drm/panel/panel-kingdisplay-kd097d04.c

## Purpose
This file provides a DRM MIPI-DSI panel driver for the Kingdisplay KD097D04 9.7-inch panel. It programs a fixed vendor initialization table and exposes a 1536x2048 display mode.

## Important APIs/data structures
`struct kingdisplay_panel` contains the embedded `drm_panel`, DSI link, `"power"` regulator, and optional enable GPIO. `struct kingdisplay_panel_cmd` stores two-byte generic-write commands. `init_code[]` contains voltage, VCOM, gamma, GOA mux, timing, and GOE settings. `kingdisplay_panel_funcs` supplies `disable`, `unprepare`, `prepare`, and `get_modes` callbacks.

## Control flow
`kingdisplay_panel_probe()` configures the DSI link for four-lane RGB888 video burst with LPM and no EoT, allocates state, registers resources through `kingdisplay_panel_add()`, then attaches to the DSI host. `prepare()` pulls enable low, enables the regulator, waits, raises enable, writes every `init_code` entry over generic DSI, exits sleep, waits 120 ms, and sends display-on. On init failure it deasserts enable and disables power. `disable()` sends display-off. `unprepare()` enters sleep, waits, drops enable, and disables the regulator. `get_modes()` duplicates the single fixed mode and sets physical size and bpc.

## Dependencies
The driver depends on MIPI DSI generic and DCS helpers, DRM panel/mode helpers, one regulator named `"power"`, optional `"enable"` GPIO, and optional device-tree backlight.

## Integration points
It binds through `compatible = "kingdisplay,kd097d04"` and registers as `panel-kingdisplay-kd097d04`. The mode is advertised through the DRM connector with 147 mm by 196 mm size and 8 bpc.

## Risks
The init sequence is documented as vendor-supplied rather than datasheet-derived, making register-level review difficult. The optional enable GPIO is silently ignored on acquisition failure after debug logging, so a bad GPIO property may degrade to power-only sequencing. The driver does not call panel disable/unprepare during remove, leaving shutdown sequencing to upper layers.

## Test/build signals
Useful signals are successful module build, OF match probe, DSI host attach, no init write errors, the advertised 1536x2048 mode, and clean suspend/remove paths with regulator disable. Hardware testing should verify timing, orientation, backlight, and repeated blank/unblank cycles.
