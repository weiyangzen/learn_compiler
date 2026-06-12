# Research: sources/linux/drivers/gpu/drm/panel/panel-ebbg-ft8719.c

## Purpose

This file implements a DRM MIPI-DSI panel driver for the EBBG FT8719 video-mode panel. It covers the panel's regulator sequencing, reset pulse, minimal DCS initialization, display mode publication, optional backlight binding, and DSI device attach/remove lifecycle.

## Important APIs/Data Structures

- `struct ebbg_ft8719` is the per-panel state. It embeds `struct drm_panel`, stores the bound `struct mipi_dsi_device`, a three-entry regulator bulk array, and the reset GPIO.
- `regulator_names` and `regulator_enable_loads` define the required supplies: `vddio`, `vddpos`, and `vddneg`, with load requests applied during probe.
- `ebbg_ft8719_panel_funcs` exposes `.prepare`, `.unprepare`, and `.get_modes` to the DRM panel core.
- `ebbg_ft8719_mode` is the fixed 1080x2246 mode and physical size advertised to connectors.
- The driver registers through `struct mipi_dsi_driver ebbg_ft8719_driver` and matches `ebbg,ft8719`.

## Control Flow

- Probe allocates `struct ebbg_ft8719` with `devm_drm_panel_alloc()`, fetches all regulators, sets regulator loads, gets an active-high reset GPIO initially driven high, configures DSI for four RGB888 lanes, binds an optional backlight, adds the DRM panel, and attaches to the DSI host.
- `ebbg_ft8719_prepare()` enables all supplies, performs the reset sequence, and calls `ebbg_ft8719_on()`.
- `ebbg_ft8719_reset()` toggles the reset GPIO low, high, low with short microsecond delays before DCS initialization.
- `ebbg_ft8719_on()` enters low-power DSI mode, programs brightness/control/power-save DCS registers, exits sleep, waits 90 ms, and turns the display on. It returns the accumulated multi-command error.
- `ebbg_ft8719_unprepare()` sends the off sequence, drives reset high, and disables all regulators.
- Remove detaches from the DSI host and removes the panel object.

## Dependencies

- DRM panel, DRM mode, and DRM MIPI-DSI helpers provide panel registration, mode duplication, DCS writes, and DSI attach/detach.
- Linux regulator bulk APIs provide the three supply rails and load configuration.
- GPIO descriptor APIs provide the reset line.
- Device tree provides `ebbg,ft8719`, regulator names, `reset-gpios`, and optional backlight linkage consumed by `drm_panel_of_backlight()`.

## Integration Points

- The panel integrates with a MIPI-DSI host through `mipi_dsi_attach()` using four lanes, `MIPI_DSI_FMT_RGB888`, video burst mode, non-continuous clock, and low-power command transfers during initialization.
- The DRM connector receives the duplicated fixed mode and display dimensions through `ebbg_ft8719_get_modes()`.
- Backlight control is external to this file when a DT backlight is present; the file also sets DCS display brightness to full scale during panel-on.
- Regulator load configuration is part of probe-time power integration, so board regulator constraints must accept the requested loads.

## Risks

- `ebbg_ft8719_prepare()` does not disable regulators if `ebbg_ft8719_on()` fails; it only asserts reset high before returning the error. Callers rely on later unprepare or reprobe cleanup to recover.
- The reset polarity is implicit in the chosen GPIO output values and DT flags; an inverted board description would break the sequence.
- The off path ignores the return value from `ebbg_ft8719_off()` in `unprepare()`, so failed DCS sleep/display-off commands do not block regulator shutdown.
- The mode is hard-coded. Any panel variant with different porch timings or physical size needs a separate descriptor or compatible rather than runtime discovery.

## Test/Build Signals

- Build signal: this file should compile when DRM panel and MIPI-DSI support are enabled, with module metadata for `panel-ebbg-ft8719`.
- Probe signal: logs should show successful regulator acquisition, reset GPIO acquisition, panel add, and DSI attach for `ebbg,ft8719`.
- Runtime signal: prepare should produce an enabled 1080x2246 preferred mode and no accumulated DSI command errors.
- Failure signals include regulator load errors, missing `reset-gpios`, DSI attach failures, and visible blank panel if the reset or 90 ms sleep-out timing is wrong.
