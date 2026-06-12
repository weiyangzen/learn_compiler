# Research: sources/linux/drivers/gpu/drm/panel/panel-lg-ld070wx3.c

## Purpose
This file implements a DRM MIPI-DSI driver for the LG LD070WX3-SL01 panel. It exposes a fixed 800x1280 mode and performs a short DSI initialization after enabling two supplies.

## Important APIs/data structures
`struct lg_ld070wx3` embeds the DRM panel, stores the DSI device, and stores bulk regulator handles. The supply template lists `"vdd"` and `"vcc"`. Panel callbacks are in `lg_ld070wx3_panel_funcs`, and mode publication uses `drm_connector_helper_get_modes_fixed()`.

## Control flow
`lg_ld070wx3_probe()` allocates the panel, gets the two regulators with `devm_regulator_bulk_get_const()`, configures four-lane RGB888 DSI video mode with LPM, attaches optional backlight, adds the panel, and attaches DSI with devm cleanup. `prepare()` enables both supplies, waits 115 ms, sends a DCS soft reset, waits, writes impedance/test-mode/MIPI-drive settings, and returns accumulated DSI errors. `unprepare()` enters sleep, disables supplies, and waits one second before allowing another power-up.

## Dependencies
The driver depends on DRM panel/probe helpers, MIPI DSI DCS multi-context helpers, two regulators, and optional device-tree backlight.

## Integration points
The OF compatible is `lg,ld070wx3-sl01`, and the module registers as `panel-lg-ld070wx3`. It integrates with a DSI host through `DRM_MODE_CONNECTOR_DSI` and fixed-mode helper reporting physical size.

## Risks
The one-second power-off delay is required by the source comments and may surprise suspend/resume latency expectations. The init commands are small but undocumented in code. `unprepare()` ignores regulator disable return values and returns success even if the sleep-in command fails.

## Test/build signals
Build should cover DSI multi-context helpers and regulator bulk APIs. Runtime tests should validate regulator names, DSI attach, the 800x1280 fixed mode, backlight lookup, repeated blank/unblank cycles with the mandated off delay, and no accumulated DSI errors during `prepare()`.
