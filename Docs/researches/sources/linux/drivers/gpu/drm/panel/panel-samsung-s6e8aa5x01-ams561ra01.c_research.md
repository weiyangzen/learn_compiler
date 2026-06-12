# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-s6e8aa5x01-ams561ra01.c

## Purpose

This file implements a DRM MIPI-DSI panel driver for the Samsung AMS561RA01 panel using the S6E8AA5X01 controller. It exposes the panel through `struct drm_panel`, supplies one fixed 720x1480 display mode, drives regulator and reset sequencing, and owns a custom backlight device that maps brightness indexes to Samsung manufacturer command set gamma/AID tables.

## Important APIs/Data Structures

The main private state is `struct s6e8aa5x01_ams561ra01_ctx`, which embeds `struct drm_panel` and stores the `struct mipi_dsi_device`, the registered `struct backlight_device`, reset GPIO, regulator bulk array, and regulator count. `s6e8aa5x01_ams561ra01_cmds[]` is the largest data object: each entry contains a 34-byte gamma command and a 3-byte AID command, indexed directly by the backlight brightness value. Manufacturer command constants such as `MCS_GAMMACTL`, `MCS_AIDCTL`, `MCS_ACCESSPROT`, and `MCS_GAMMAUPD` define the panel-specific DCS/MCS command stream.

The DRM callbacks are collected in `s6e8aa5x01_ams561ra01_panel_funcs`: `.prepare`, `.unprepare`, `.enable`, `.disable`, and `.get_modes`. Backlight integration is handled by `s6e8aa5x01_ams561ra01_bl_ops`, whose `.update_status` writes unlocked gamma/AID values and triggers a gamma update.

## Control Flow

Probe allocates the panel with `devm_drm_panel_alloc()`, stores driver data with `mipi_dsi_set_drvdata()`, gets `vdd` and `vci` regulators with `devm_regulator_bulk_get_const()`, optionally gets a reset GPIO, registers a managed backlight, programs the DSI endpoint for four RGB888 lanes in video burst mode with no HFP, marks `prepare_prev_first`, adds the DRM panel, and attaches to the DSI host with `devm_mipi_dsi_attach()`.

Prepare enables regulators and performs a reset pulse sequence. Enable exits sleep mode, waits 100 ms, unlocks MCS access, writes panel setup commands for pentile, PCD, error flag, display control, and LTPS control, locks MCS access again, then sets display on. Backlight updates only write if `ctx->panel.enabled` is true, which avoids sending brightness table commands while the panel is off. Disable sends display off, waits, enters sleep mode, and waits 150 ms. Unprepare drives reset inactive/high and disables regulators.

## Dependencies

The driver depends on Linux GPIO, regulator, backlight, module, OF, and DRM MIPI-DSI/panel/mode helpers. It relies on MIPI DSI multi-context helpers for accumulated command error handling. Device tree must provide a compatible string of `samsung,s6e8aa5x01-ams561ra01`, `vdd`/`vci` supplies, and optionally a `reset` GPIO. The DSI host must support four-lane RGB888 video burst operation.

## Integration Points

The module registers as a `mipi_dsi_driver` named `panel-samsung-s6e8aa5x01-ams561ra01`. Its panel is consumed by a DRM bridge or encoder through the standard DRM panel API. Display mode discovery uses `drm_connector_helper_get_modes_fixed()` with a 720x1480 preferred mode and physical size of 62 mm by 128 mm. Brightness integrates through the Linux backlight subsystem, not through a DT-provided external backlight.

## Risks

Brightness is used as a direct index into `s6e8aa5x01_ams561ra01_cmds[]`; correctness depends on `max_brightness` staying exactly aligned with the table length. The gamma/AID table is large and opaque, so transcription errors can produce subtle luminance or color issues. Reset polarity is panel-specific: the code requests `GPIOD_ASIS` and then actively toggles values, so mismatched device-tree GPIO polarity would break bring-up. Error handling in enable accumulates DSI command failures, but already-sent partial command sequences cannot be rolled back.

## Test/Build Signals

Build coverage should include this file with `CONFIG_DRM_PANEL_SAMSUNG_S6E8AA5X01_AMS561RA01` or the corresponding panel Makefile entry enabled. Useful runtime signals are successful DSI attach, panel mode enumeration as 720x1480, no regulator or reset GPIO probe errors, and successful display on/off transitions. Backlight testing should sweep all exposed brightness values, especially the minimum and maximum indexes, while watching for DSI command errors from `update_status`.
