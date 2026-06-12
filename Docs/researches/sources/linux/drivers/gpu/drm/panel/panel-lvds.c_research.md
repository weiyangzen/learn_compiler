# Research: sources/linux/drivers/gpu/drm/panel/panel-lvds.c

## Purpose
This is a generic DRM panel driver for simple LVDS panels whose timings and data mapping are described in device tree. Unlike the DSI-specific panel drivers, it has no hard-coded panel mode or vendor command sequence.

## Important APIs/data structures
`struct panel_lvds` embeds `drm_panel` and stores the parsed label, `drm_display_mode`, bus flags, bus format, optional regulator, optional enable/reset GPIOs, and orientation. `panel_lvds_parse_dt()` uses `of_get_drm_panel_display_mode()`, `drm_of_lvds_get_data_mapping()`, `of_drm_get_panel_orientation()`, and DT properties such as `data-mapping` and `data-mirror`.

## Control flow
`panel_lvds_probe()` allocates a LVDS connector panel, parses DT timing/orientation/bus format, optionally gets a `"power"` regulator, gets optional enable/reset GPIOs, attaches backlight, adds the panel, and stores driver data. `prepare()` enables the optional regulator and enable GPIO. `unprepare()` disables enable GPIO and regulator. `get_modes()` duplicates the parsed DT mode, marks it driver/preferred, sets bus format/flags, and propagates orientation. `get_orientation()` returns the parsed orientation.

## Dependencies
The driver depends on platform devices, OF display timing parsing, DRM OF LVDS mapping helpers, DRM panel APIs, optional regulator/GPIO/backlight resources, and LVDS data-mapping bindings.

## Integration points
It binds to `compatible = "panel-lvds"` and exposes `DRM_MODE_CONNECTOR_LVDS`. The display controller consumes bus flags and format derived from DT rather than driver constants.

## Risks
Bad or missing DT properties are fatal: timing, orientation, and `data-mapping` must parse correctly. The reset GPIO is requested but not actively toggled in prepare/unprepare, so it is only initialized to an output state by gpiolib. The file explicitly does not handle complex multi-supply sequencing.

## Test/build signals
Validation should include DT schema correctness, successful timing parsing, expected LVDS bus format for the chosen mapping, orientation propagation, optional regulator/backlight handling, and enable GPIO transitions. Build coverage needs DRM OF helpers and platform-driver registration.
