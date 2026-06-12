# Research: sources/linux/drivers/gpu/drm/panel/panel-asus-z00t-tm5p5-n35596.c

## Purpose
Implements a MIPI DSI DRM panel driver for the ASUS Z00T TM5P5 NT35596 1080x1920 video-mode panel, including DSI initialization and DCS brightness control.

## Important APIs/data structures
- `struct tm5p5_nt35596` stores DRM panel, DSI device, two regulators (`vdd`, `vddio`), and reset GPIO.
- Initialization/off sequences use `mipi_dsi_multi_context` with generic and DCS writes.
- DRM panel callbacks provide prepare, unprepare, and get-modes.
- Backlight ops update and read DCS brightness with max brightness 255.

## Control flow
- Probe allocates the panel, gets regulators/reset GPIO, configures four-lane RGB888 video-burst DSI flags, creates a raw backlight, registers the panel, and attaches to the DSI host.
- Prepare enables regulators, runs the reset sequence, sends vendor initialization commands, exits sleep, turns display on, and enables brightness control. On accumulated DSI error it drops reset and disables regulators.
- Unprepare sends display-off/sleep commands, drops reset, and disables regulators.
- Brightness operations temporarily clear low-power mode before DCS brightness transactions and restore it afterward.
- Get-modes publishes a single 1080x1920 preferred mode.

## Dependencies
Uses Linux regulator, GPIO, delay, backlight, OF, and DRM MIPI DSI/panel/modes APIs. Kconfig requires DRM_MIPI_DSI and BACKLIGHT_CLASS_DEVICE.

## Integration points
Bound by compatible `asus,z00t-tm5p5-n35596`. Integrates with a MIPI DSI host through `mipi_dsi_attach()` and exposes panel backlight through the backlight subsystem.

## Risks
DSI mode flags are mutated during brightness operations; failures before restoration could leave the link in the wrong mode. The vendor command sequence is opaque and timing-sensitive. Remove detaches and removes the panel but does not explicitly disable/unprepare it, relying on panel lifecycle users.

## Test/build signals
Build with `CONFIG_DRM_PANEL_ASUS_Z00T_TM5P5_NT35596`. Runtime checks include DSI attach success, regulator/reset sequencing, panel image after prepare, brightness read/write over DCS, and clean detach on remove.
