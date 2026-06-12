# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-sofef00.c

## Purpose

This file provides a DRM MIPI-DSI panel driver for Samsung SOFEF00 DDIC panels, including the AMS628NW01 variant. It implements the standard DRM panel lifecycle, sends the required DCS/vendor setup sequence, exposes a fixed 1080x2280 display mode, and creates a platform backlight that writes large DCS brightness values.

## Important APIs/Data Structures

`struct sofef00_panel` embeds `struct drm_panel` and stores the DSI device, regulator bulk array, and reset GPIO. `sofef00_supplies[]` names three required rails: `vddio`, `vci`, and `poc`. The file uses level 2 test-key macros to unlock vendor command writes. `sofef00_panel_panel_funcs` provides `.prepare`, `.enable`, `.disable`, `.unprepare`, and `.get_modes`. `sofef00_panel_bl_ops` provides backlight `.update_status`.

## Control Flow

Probe allocates the panel, gets regulators and a required reset GPIO, sets DSI driver data, configures four RGB888 lanes with burst video, non-continuous clock, and low-power mode, marks `prepare_prev_first`, creates a backlight with brightness 512 and maximum 1023, adds the panel, and attaches to the DSI host.

Prepare enables all supplies, performs the reset pulse sequence, then calls `sofef00_panel_on()`. The on function forces low-power DSI mode, exits sleep, enables tear-on in vblank mode under a test-key window, writes a small vendor setup sequence to `0xb0`/`0xb6`, sets control display, and disables power-save mode. The DRM `.enable` callback then sends display on. `.disable` sends display off and sleep mode with required waits, while `.unprepare` only disables regulators.

## Dependencies

The driver depends on Linux delay, GPIO, module, OF, regulator, backlight, MIPI display, and DRM MIPI-DSI/panel/mode helper APIs. Device tree must match either `samsung,sofef00` or `samsung,sofef00-ams628nw01`, provide `vddio`, `vci`, and `poc` supplies, and provide a `reset` GPIO. A compatible DSI host must support the configured four-lane RGB888 burst-video link.

## Integration Points

The module registers as `panel-samsung-sofef00` through `module_mipi_dsi_driver()`. Mode integration is through `drm_connector_helper_get_modes_fixed()` with a 1080x2280 preferred mode and 68 mm by 145 mm physical size. Backlight integration is internal to the panel driver through `devm_backlight_device_register()`, and the panel pointer receives that backlight before `drm_panel_add()`.

## Risks

The split between `.prepare` and `.enable` is important: sleep exit and configuration happen in prepare, but display on is delayed until enable. Calling sequences from a host that violates DRM panel ordering could make brightness or display commands happen at the wrong time. `.disable` ignores the return value from `sofef00_panel_off()`, so command failures are not propagated. The legacy compatible string means old device trees may bind to this driver even when panel-specific timing or supply naming differs.

## Test/Build Signals

Build testing should include DRM panel, MIPI-DSI, regulator, GPIO, and backlight support. Runtime validation should confirm probe succeeds for both compatible strings, the connector exposes the 1080x2280 preferred mode, display enable/disable works across suspend-like cycles, and backlight writes work from 0 to 1023. DSI error logs during the test-key sequence or power-save/control-display writes are primary bring-up signals.
