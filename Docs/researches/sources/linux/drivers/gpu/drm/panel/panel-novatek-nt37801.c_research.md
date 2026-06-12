# Research: sources/linux/drivers/gpu/drm/panel/panel-novatek-nt37801.c

## Purpose
This driver supports Novatek NT37801/NT37810 AMOLED MIPI DSI panels that require Display Stream Compression. It provides a 1440x3200 120 Hz fixed mode, DSC configuration, regulator/reset sequencing, DCS brightness, and panel command initialization.

## Important APIs/Data Structures
`struct novatek_nt37801` stores the DRM panel, DSI device, `drm_dsc_config`, reset GPIO, and const bulk supplies (`vddio`, `vci`, `vdd`). `novatek_nt37801_switch_page` selects vendor pages via command `0xf0`. The key lifecycle functions are `novatek_nt37801_prepare`, `novatek_nt37801_unprepare`, `novatek_nt37801_on`, and `novatek_nt37801_off`. Backlight support is an internal raw backlight with 12-bit brightness range.

## Control Flow
Probe allocates the panel, gets const regulator bulk data, reset GPIO, sets 4-lane RGB888 DSI with no-EOT and non-continuous clock flags, creates DCS backlight, adds the panel, configures `dsi->dsc`, fills DSC version/slice/bit-depth fields, and attaches DSI. Prepare enables supplies, toggles reset, sends vendor commands, packs and transmits the DSC PPS, enables DSI compression mode, and waits before returning. Unprepare sends display-off/sleep, asserts reset, and disables all supplies.

## Dependencies
The file depends on DRM DSC helpers (`drm_dsc_pps_payload_pack`), MIPI DSI compression/PPS APIs, DRM panel/probe helpers, GPIO, regulator bulk const APIs, and backlight.

## Integration Points
The OF compatible is `novatek,nt37801`. DSI integration is DSC-only: `dsi->dsc` is set unconditionally, and `mipi_dsi_picture_parameter_set` plus `mipi_dsi_compression_mode` are required for a working display. Modes are published through `drm_connector_helper_get_modes_fixed`.

## Risks
Any mismatch between DSC parameters and host encoder capabilities will break display output. The command stream and DSC geometry are hard-coded for this panel. Backlight uses large DCS brightness and temporarily leaves LPM. Error handling on prepare disables supplies and asserts reset, which is important to preserve after future edits.

## Test/Build Signals
Build validation must include DRM DSC helper symbols. Runtime checks should confirm PPS transmission, compression-mode enable, fixed 1440x3200 mode, DSI attach, and usable DCS backlight over the panel's expected command mode.
