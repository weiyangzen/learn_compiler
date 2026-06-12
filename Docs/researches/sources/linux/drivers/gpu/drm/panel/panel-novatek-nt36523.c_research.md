# Research: sources/linux/drivers/gpu/drm/panel/panel-novatek-nt36523.c

## Purpose
This driver supports Novatek NT36523-based MIPI DSI panels, including Lenovo J606F BOE and Xiaomi Elish BOE/CSOT variants. It covers both single-DSI and dual-DSI panel wiring and exposes fixed display modes, orientation, power sequencing, and either DCS or external backlight handling through `drm_panel`.

## Important APIs/Data Structures
`struct panel_info` is the runtime object embedded around `struct drm_panel`; it stores up to two `mipi_dsi_device` links, the matched `panel_desc`, reset GPIO, `vddio`, backlight, and orientation. `struct panel_desc` is the per-panel descriptor with mode array, physical size, DSI lanes/format/flags, `mipi_dsi_device_info` for secondary DSI, init callback, and booleans for dual DSI and DCS backlight. The main APIs are `nt36523_prepare`, `nt36523_disable`, `nt36523_unprepare`, `nt36523_get_modes`, `nt36523_get_orientation`, and DCS backlight ops using large brightness commands.

## Control Flow
Probe allocates the panel, gets `vddio` and reset GPIO, reads match data, optionally locates and registers a secondary DSI endpoint through OF graph, reads panel orientation, resolves or creates backlight support, adds the panel, then configures and attaches every DSI link. Prepare enables power, runs the reset pulse train, and calls the descriptor-specific vendor init sequence. Disable sends display-off and sleep commands to all active DSI devices. Unprepare asserts reset and disables `vddio`.

## Dependencies
The file depends on DRM panel/connector/mode helpers, MIPI DSI multi-context helpers including dual DCS writes, OF graph lookup for secondary DSI, GPIO, regulator, and backlight subsystems.

## Integration Points
OF compatibles map to `j606f_boe_desc`, `elish_boe_desc`, and `elish_csot_desc`. Dual-DSI integration depends on graph port index 1 resolving to a second DSI host. `drm_panel_of_backlight` is used unless the panel descriptor requires an internal DCS backlight.

## Risks
The initialization sequences are opaque vendor command streams with little validation. Dual-DSI failures can occur if graph endpoints or host probe order are wrong. Backlight DCS operations temporarily clear `MIPI_DSI_MODE_LPM`, so error paths must preserve mode flags. Prepare failure disables `vddio` but does not undo panel registration because registration happens during probe.

## Test/Build Signals
Build coverage requires MIPI DSI, DRM panel, OF graph, regulator, GPIO, and backlight support. Runtime signals are successful DSI attach for one or two hosts, orientation property parsing, mode enumeration for the matched panel, and visible display after the reset/init sequence.
