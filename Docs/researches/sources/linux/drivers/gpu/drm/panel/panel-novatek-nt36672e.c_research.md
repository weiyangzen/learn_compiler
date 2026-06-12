# Research: sources/linux/drivers/gpu/drm/panel/panel-novatek-nt36672e.c

## Purpose
This driver supports a Novatek NT36672E FHD+ MIPI DSI video panel. It programs a fixed 1080x2408 60 Hz mode, manages three power rails, reset sequencing, panel initialization pages, and external backlight discovery.

## Important APIs/Data Structures
`struct panel_desc` holds the display mode, physical dimensions, DSI flags/format/lanes, panel name, and an initialization callback. `struct nt36672e_panel` embeds `struct drm_panel` and stores the DSI device, reset GPIO, three `regulator_bulk_data` supplies, and descriptor. The page-switch macro writes command `0xff`; `nt36672e_enable_reload_cmds` writes reload command `0xfb`. The central functions are `nt36672e_power_on`, `nt36672e_on`, `nt36672e_off`, `nt36672e_panel_prepare`, and `nt36672e_panel_get_modes`.

## Control Flow
Probe allocates the panel, obtains match data, fills bulk regulator names and current loads, gets reset GPIO, stores DSI data, applies descriptor DSI parameters, resolves the backlight, marks `prepare_prev_first`, adds the panel, and attaches to the DSI host. Prepare enables regulators, toggles reset high/low/high with 10-20 ms sleeps, runs the descriptor init sequence, exits sleep, waits 120 ms, turns the display on, and waits 100 ms. Unprepare sends display-off and sleep commands, powers off, and reports power-off errors only in logs.

## Dependencies
The file depends on MIPI DSI multi-context helpers, DRM panel/mode APIs, regulator bulk APIs with initial loads, GPIO descriptors, OF match data, and device-tree backlight parsing.

## Integration Points
The compatible string `novatek,nt36672e` maps to `nt36672e_panel_desc`. DSI is configured for 4 lanes, RGB888, video mode, low-power commands, and non-continuous clock. The panel gets a device-tree backlight via `drm_panel_of_backlight`.

## Risks
Initialization is a long command stream spread across multiple vendor pages; register semantics are mostly implicit. `nt36672e_off` clears LPM before sleep/off, so hosts must support high-speed command transfer at that stage. The gamma/power page writes and reset polarity are panel-specific and likely not reusable across variants.

## Test/Build Signals
Useful signals are successful regulator/reset/backlight probe, DSI attach, exactly one preferred 1080x2408 mode, and panel wake/sleep without DSI accumulated errors. Build coverage requires DRM MIPI DSI, GPIO, OF, and regulator subsystems.
