# Research: sources/linux/drivers/gpu/drm/panel/panel-visionox-vtdr6130.c

## Purpose
This file implements a DRM MIPI-DSI panel driver for the Visionox VTDR6130 AMOLED panel. It powers and resets the panel, sends a vendor initialization command sequence, exposes a single 1080x2400 144 Hz mode, and registers raw DCS brightness control.

## Important APIs/Data Structures
The state object is `struct visionox_vtdr6130`, containing a `drm_panel`, DSI device, reset GPIO, and regulator bulk array for `vddio`, `vci`, and `vdd`. Important APIs include `devm_drm_panel_alloc()`, `mipi_dsi_dcs_write_seq_multi()`, `mipi_dsi_dcs_set_tear_on_multi()`, `mipi_dsi_dcs_exit_sleep_mode_multi()`, `mipi_dsi_dcs_set_display_brightness_large()`, `drm_mode_duplicate()`, and `mipi_dsi_attach()`.

## Control Flow
Probe allocates the panel, gets three supplies and reset GPIO, configures four RGB888 DSI lanes in video mode with no EOT packet and non-continuous clock, creates a raw backlight, registers the panel, and attaches to the DSI host. `prepare()` enables supplies, runs the three-step reset sequence, sends the initialization sequence through `visionox_vtdr6130_on()`, exits sleep, waits, and turns display on. On initialization error it asserts reset and disables supplies. `unprepare()` sends display-off and sleep-mode commands, asserts reset, and disables supplies. `get_modes()` duplicates the static 144 Hz mode and marks it preferred.

## Dependencies
The file depends on DRM panel and MIPI DSI helpers, MIPI DCS definitions, Linux GPIO/regulator/backlight/delay/module support, and a device tree compatible of `"visionox,vtdr6130"` with named supplies and reset GPIO.

## Integration Points
The panel is exposed through `drm_panel_funcs`, attached to the MIPI DSI bus via `module_mipi_dsi_driver()`, and connected to backlight core through panel-owned `backlight_ops`. Display dimensions are copied into connector display info from the fixed mode.

## Risks
The command sequence is hard-coded and panel-specific, including long multi-byte vendor commands and a fixed 144 Hz timing. Backlight update sends large brightness directly without manipulating DSI mode flags in this function, so it relies on the broader DSI state being acceptable. Reset polarity differs from some other Visionox drivers, so board description mistakes can hold the panel in reset or release it too early.

## Test/Build Signals
Build signals include successful compilation against DRM MIPI DSI and backlight helpers. Runtime signals include successful DSI attach/detach, one preferred 1080x2400 mode at the expected physical size, no accumulated DSI errors during prepare, clean unprepare power-down, and visible brightness changes across the 0 to 4095 range.
