# Research: sources/linux/drivers/gpu/drm/panel/panel-xinpeng-xpp055c272.c

## Purpose
This file implements a DRM MIPI-DSI panel driver for the Xinpeng XPP055C272 5.5 inch 720x1280 panel. It handles regulators, optional reset GPIO, a vendor initialization sequence, DSI video-burst setup, connector mode reporting, and optional device-tree backlight hookup.

## Important APIs/Data Structures
The main state is `struct xpp055c272`, containing a device pointer, embedded `drm_panel`, optional reset GPIO, and separate `vci` and `iovcc` regulators. The file defines many manufacturer-specific DSI command opcodes. Important APIs include `mipi_dsi_dcs_write_seq_multi()`, `mipi_dsi_dcs_exit_sleep_mode_multi()`, `mipi_dsi_dcs_set_display_on_multi()`, `drm_panel_of_backlight()`, `drm_mode_duplicate()`, and `mipi_dsi_attach()`.

## Control Flow
Probe allocates the panel, gets optional reset, gets `vci` and `iovcc`, configures four RGB888 DSI lanes in video burst low-power mode with no EOT packet, resolves an external backlight, adds the panel, and attaches to DSI. `prepare()` enables `vci`, then `iovcc`, pulses reset, waits, sends the undocumented vendor initialization sequence, exits sleep, waits 120 ms, sets display on, waits 50 ms, and unwinds regulators on error. `unprepare()` sends display off and sleep mode, then disables both supplies. `get_modes()` duplicates the static 720x1280 mode and marks it preferred.

## Dependencies
The file depends on Linux GPIO/regulator/delay/module/of support, DRM panel/mode/MIPI DSI helpers, and MIPI DCS definitions. The device-tree compatible is `"xinpeng,xpp055c272"` and the board may supply an external backlight node.

## Integration Points
It integrates with DRM through `drm_panel_funcs`, DSI through `module_mipi_dsi_driver()`, and panel/backlight device-tree wiring through `drm_panel_of_backlight()`. Its static mode provides connector physical dimensions for display info.

## Risks
The init sequence is vendor-provided without documentation, making command-level validation difficult. `unprepare()` does not wait after entering sleep before disabling regulators, unlike some panel drivers. The reset GPIO is optional, so hardware designs without reset must rely entirely on regulator cycling. The DSI mode flags are fixed to video burst and low-power transmission; incompatible hosts or panels may require timing/flag changes.

## Test/Build Signals
Build signals include successful compilation with DRM panel and MIPI DSI support. Runtime signals include DSI attach success, one preferred 720x1280 mode, no accumulated DSI errors from the multi-context sequence, correct regulator unwind on forced failures, and working external backlight behavior if a backlight is declared.
