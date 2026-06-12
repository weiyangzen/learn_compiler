# Research: sources/linux/drivers/gpu/drm/panel/panel-himax-hx83121a.c

## Purpose
This driver supports Himax HX83121A-based MIPI-DSI panels, including BOE and CSOT PPC357DB1-4 variants. It can run in normal or DSC mode through the `enable_dsc` module parameter and supports dual-DSI panels.

## Important APIs/data structures
`struct himax` stores the DRM panel, up to two DSI devices, matched `panel_desc`, DSC configuration, reset GPIO, regulators, and backlight. `struct panel_desc` captures physical size, bpc, DSI lanes/format/flags, DSC config and modes, non-DSC modes, init callbacks for DSC and non-DSC paths, and booleans for dual DSI and DCS backlight.

Key callbacks are `himax_prepare`, `himax_unprepare`, and `himax_get_modes`. `himax_create_backlight` creates a raw DCS backlight, while `himax_bl_update_status` writes large DCS brightness values.

## Control flow
Probe allocates the panel, gets `vddi`, `avdd`, and `avee`, obtains reset GPIO, reads match data, copies the DSC config, and optionally discovers/registers a secondary DSI device from the graph endpoint. It chooses an internal DCS backlight or an OF backlight, registers the panel, then attaches one or both DSI devices with descriptor-provided lane, format, flags, and optional `dsc` pointer.

Prepare enables regulators, resets the panel, chooses the DSC or non-DSC init sequence based on `enable_dsc`, and on DSC mode sends a packed PPS and enables compression mode before enabling the backlight. Unprepare enters sleep, asserts reset, and disables regulators. Mode reporting advertises either the DSC mode array or non-DSC mode array, marking the first mode preferred.

## Dependencies
The file depends on DRM panel APIs, DRM DSC helpers, MIPI DSI and graph helpers, GPIO, regulators, backlight, OF graph lookup, and MIPI display constants.

## Integration points
Compatibles `boe,ppc357db1-4` and `csot,ppc357db1-4` select panel descriptors. Dual-DSI integration requires a secondary DSI endpoint discoverable through OF graph index 1. The DSI host sees `dsi->dsc` only when the module parameter enables DSC. Backlight integration is internal DCS for the current descriptors.

## Risks
`enable_dsc` changes both advertised timings and runtime compression setup, so mismatched boot parameters and display pipeline capabilities can break modesetting. Dual-DSI ordering is important because `to_primary_dsi` uses DSI1 for synchronization on dual panels. The code assumes `desc->dsc_cfg` exists and copies it unconditionally. Brightness mapping is noted as a TODO, so raw brightness may not correspond to perceptual levels.

## Test/build signals
Build should cover DRM DSC helper symbols, MIPI DSI, OF graph, regulators, GPIO, and backlight. Runtime signals include successful secondary DSI host discovery for dual panels, successful attachment of both DSI devices, correct non-DSC single mode when `enable_dsc=0`, two DSC modes and active PPS/compression when `enable_dsc=1`, and working DCS backlight enable/brightness writes.
