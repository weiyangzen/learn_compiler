# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-s6e8fc0-m1906f9.c

## Purpose

This file implements a DRM MIPI-DSI panel driver for a Samsung S6E8FC0 based M1906F9 panel. It handles panel reset and regulator sequencing, sends the vendor initialization command sequence, exposes one fixed 720x1560 mode, and registers a raw backlight that reads and writes large DCS brightness values.

## Important APIs/Data Structures

`struct s6e8fc0_ctx` embeds `struct drm_panel` and stores the DSI device, bulk regulators, and reset GPIO. The supply list contains `vdd` and `vci`. The file defines helper macros for level 2 and level 3 Samsung test keys, implemented with `mipi_dsi_dcs_write_seq_multi()`. `s6e8fc0_m1906f9_panel_funcs` wires up prepare, unprepare, and mode enumeration. `s6e8fc0_bl_ops` provides `.update_status` and `.get_brightness` via large DCS brightness commands.

## Control Flow

Probe allocates the managed DRM panel, gets the two regulators, obtains a required reset GPIO initialized high, stores the context as DSI driver data, configures the DSI link for four RGB888 lanes using video burst mode and non-continuous clocking, marks `prepare_prev_first`, creates a backlight with default brightness 512 and maximum 1023, adds the panel, and attaches to the DSI host.

Prepare enables regulators, toggles reset low/high/low with short sleeps, then calls `s6e8fc0_m1906f9_on()`. The on sequence opens test keys, writes initial brightness/control-display state, exits sleep, waits 50 ms, turns the display on, writes vendor registers around `0xed`, `0xe1`, and `0xf4`, then closes the test keys. Unprepare sends display off and sleep commands, drives reset high, and disables regulators. Backlight updates temporarily clear `MIPI_DSI_MODE_LPM` for the command transaction and restore low-power mode afterward.

## Dependencies

The driver uses Linux backlight, delay, GPIO, module, regulator, MIPI display, and DRM MIPI-DSI/panel/probe-helper APIs. It depends on a device-tree node compatible with `samsung,s6e8fc0-m1906f9`, `vdd` and `vci` supplies, and a `reset` GPIO. The DSI host must accept the configured four-lane RGB888 video burst stream.

## Integration Points

The module registers a `mipi_dsi_driver` named `panel-samsung-s6e8fc0-m1906f9`. DRM integration is through `drm_panel_add()` and a fixed-mode helper returning the preferred 720x1560 mode with 65 mm by 140 mm physical size. The panel owns a backlight device named from the DSI device and exposes DCS brightness control to userspace through the standard backlight class.

## Risks

The vendor sequence is tightly ordered and contains test-key unlock windows; changes to command order or low-power mode flags can leave the panel in a partially configured state. The backlight callbacks mutate `dsi->mode_flags` without additional locking, relying on normal backlight and panel call ordering. On prepare failure the code cleans up reset and regulators, but it cannot undo any DSI commands already accepted by the controller. The driver assumes reset GPIO active state matches the requested `GPIOD_OUT_HIGH` convention.

## Test/Build Signals

Build signals are successful compilation of this panel driver with DRM MIPI-DSI and backlight support. Runtime signals include regulator acquisition, reset GPIO acquisition, DSI attach success, the connector reporting the 720x1560 preferred mode, and no DSI accumulated errors from prepare/unprepare. Backlight validation should cover both writes and reads across the 0-1023 range and verify that mode flags return to low-power mode after each transaction.
