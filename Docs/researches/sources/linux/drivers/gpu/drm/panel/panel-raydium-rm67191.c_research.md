# Research: sources/linux/drivers/gpu/drm/panel/panel-raydium-rm67191.c

## Purpose
This driver supports Raydium RM67191 MIPI DSI panels. It provides a 1080x1920 fixed mode, vendor command-set programming, regulator/reset sequencing, DCS backlight, and configurable DSI video mode from device-tree properties.

## Important APIs/Data Structures
`struct cmd_set_entry` stores manufacturer command pairs in `manufacturer_cmd_set`. `struct rad_panel` embeds the DRM panel and stores the DSI device, reset GPIO, backlight, regulator bulk array, supply count, and prepared state. `rad_bus_formats` and `rad_bus_flags` advertise RGB bus options. `color_format_from_dsi_format` maps DSI pixel format to panel DCS color-format values.

## Control Flow
Probe allocates the panel, sets default RGB888 video/HSE flags, optionally adjusts video mode from the `video-mode` property, reads `dsi-lanes`, gets optional reset GPIO, registers a raw backlight, gets `v3p3` and `v1p8` regulators, adds the panel, and attaches DSI. Prepare enables regulators and applies reset. Enable enters LPM, sends the vendor command list, switches to user command set, soft-resets, sets DSI/tear/pixel-format state, exits sleep, turns display on, and enables backlight. Disable disables backlight, sends display-off and sleep. Unprepare briefly asserts/release reset for touch-controller continuity, disables regulators, and clears prepared.

## Dependencies
The driver uses DRM panel/mode APIs, MIPI DSI generic and DCS APIs, regulator bulk APIs, optional GPIO, backlight registration, OF property reads, and media bus format definitions.

## Integration Points
The OF compatible is `raydium,rm67191`. Device tree must provide `dsi-lanes`; optional `video-mode` selects burst, sync-event, or sync-pulse behavior. The connector advertises RGB888/RGB666/RGB565 bus formats and DE-low/posedge bus flags.

## Risks
The manufacturer command list is opaque vendor data. Backlight get/update returns 0 when the panel is not prepared, which can hide attempted early brightness changes. The unprepare reset behavior is tailored for systems where touch shares reset-related connectivity. Invalid `video-mode` only warns and leaves defaults.

## Test/Build Signals
Runtime checks should verify required `dsi-lanes`, regulator enable/disable, vendor command writes, DCS brightness after prepare, selected video mode flags, and one preferred 1080x1920 mode. Build requires DRM MIPI DSI, regulator, GPIO, backlight, and media bus format support.
