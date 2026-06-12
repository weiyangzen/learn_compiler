# Research: sources/linux/drivers/gpu/drm/panel/panel-hydis-hv101hd1.c

## Purpose
This is a compact DRM MIPI-DSI panel driver for the Hydis HV101HD1 panel. It exposes one fixed 1366x768 mode and a simple sleep/display-on power sequence.

## Important APIs/data structures
`struct hv101hd1` contains the `drm_panel`, DSI device pointer, and constant bulk regulator pointer. `hv101hd1_supplies` names the two rails, `vdd` and `vio`.

The DRM callbacks are `hv101hd1_prepare`, `hv101hd1_disable`, `hv101hd1_unprepare`, and `hv101hd1_get_modes`. Probe configures two DSI lanes, RGB888 format, video mode, and low-power mode.

## Control flow
Probe allocates the panel, gets both regulators, stores DSI driver data, sets DSI transport parameters, gets a DT backlight, registers the panel, and attaches to the DSI host. Prepare enables regulators, exits sleep, waits 20 ms, turns the display on, and waits again. Disable turns display off, waits 120 ms, enters sleep, and waits 20 ms. Unprepare disables the regulators. Mode reporting duplicates the fixed mode and copies physical dimensions.

## Dependencies
The file depends on DRM panel and mode helpers, MIPI DSI DCS multi-context helpers, regulator bulk APIs, OF matching, property/error helpers, and optional backlight lookup through `drm_panel_of_backlight`.

## Integration points
The `hydis,hv101hd1` compatible binds the driver. Board descriptions must supply `vdd` and `vio`, a DSI endpoint, and optional backlight. The display pipeline sees a DSI panel with two RGB888 lanes and a preferred 1366x768 mode.

## Risks
The DSI helper accumulated error in prepare/disable is not returned; both callbacks currently return 0 after DCS operations. There is no reset GPIO or orientation handling. The fixed mode and physical dimensions must match the exact panel and mounting.

## Test/build signals
Build signal is successful compilation with DRM panel, MIPI DSI, and regulator support. Runtime signals include successful two-regulator acquisition, DSI attach, one preferred 1366x768 mode, visible display after exit-sleep/display-on, and clean sleep/regulator-off on disable/unprepare.
