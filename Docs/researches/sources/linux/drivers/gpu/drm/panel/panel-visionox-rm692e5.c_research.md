# Research: sources/linux/drivers/gpu/drm/panel/panel-visionox-rm692e5.c

## Purpose
This file implements a command-mode MIPI-DSI DRM panel driver for the Visionox RM692E5 panel. It programs a long vendor initialization sequence, exposes 1080x2400 fixed modes at 120 Hz, 90 Hz, and 60 Hz, configures Display Stream Compression, and provides 12-bit raw brightness control.

## Important APIs/Data Structures
`struct visionox_rm692e5` embeds `struct drm_panel`, stores the `struct mipi_dsi_device`, `struct drm_dsc_config`, reset GPIO, and two regulators (`vddio`, `vdd`). Important APIs include `mipi_dsi_dcs_write_seq_multi()`, `mipi_dsi_picture_parameter_set_multi()`, `mipi_dsi_compression_mode_ext_multi()`, `drm_dsc_pps_payload_pack()`, `drm_connector_helper_get_modes_fixed()`, and the "large" DCS brightness helpers.

## Control Flow
Probe allocates the panel, gets supplies and reset GPIO, configures a four-lane RGB888 DSI link, creates a backlight, registers the panel, fills DSC parameters, assigns `dsi->dsc`, and attaches with `devm_mipi_dsi_attach()`. `prepare()` enables regulators, performs the reset pulse sequence, runs `visionox_rm692e5_on()`, packs and sends the DSC PPS, enables DSI compression, waits, and unwinds regulators on error. `disable()` sends display-off and sleep-mode commands. `unprepare()` asserts reset and disables regulators. `get_modes()` iterates the three fixed mode definitions and lets the DRM helper add them.

## Dependencies
The driver depends on DRM panel, DRM MIPI DSI, DRM DSC helpers, probe helpers, Linux regulator/GPIO/backlight/delay services, and MIPI DCS definitions. It expects a `"visionox,rm692e5"` compatible device with reset GPIO and the named supplies.

## Integration Points
It integrates with the DRM connector as a DSI panel using `drm_panel_funcs` including `disable`, with the DSI host through `module_mipi_dsi_driver()`, and with DSI DSC negotiation through `dsi->dsc`. Backlight integration uses `devm_backlight_device_register()` with DCS large brightness commands.

## Risks
The vendor sequence is large and opaque, making regressions difficult to diagnose without hardware. DSC configuration is hard-coded for 540-pixel slices, 10 bits per component, and 8 bpp; mode or panel changes must stay consistent with those values. The error path in `prepare()` disables regulators but only asserts reset if panel-on fails before DSC upload. The brightness update/get paths clear low-power mode before DCS access and restore it only after success.

## Test/Build Signals
Useful build signals are successful compilation with DRM DSC and MIPI DSI helpers. Runtime signals include DSI attach success, three connector modes being reported, PPS and compression commands completing with no accumulated DSI error, visible panel output at each advertised refresh rate, and backlight values round-tripping through DCS large brightness reads.
