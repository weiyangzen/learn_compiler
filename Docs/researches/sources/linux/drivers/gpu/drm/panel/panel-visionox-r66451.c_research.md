# Research: sources/linux/drivers/gpu/drm/panel/panel-visionox-r66451.c

## Purpose
This file implements a MIPI DSI DRM panel driver for the Visionox R66451 AMOLED panel. It includes Display Stream Compression setup, vendor command programming, standard sleep/display sequencing, fixed 1080x2340 mode reporting, and DCS brightness control.

## Important APIs/data structures
`struct visionox_r66451` stores the DRM panel, DSI device, reset GPIO, and two supplies (`vddio`, `vdd`). Probe allocates and assigns a `struct drm_dsc_config` to `dsi->dsc`, with DSC 1.2, two slices, 540-pixel slice width, 20-line slice height, 8 bpc, 8 bpp, and block prediction. `visionox_r66451_on()` sends a long vendor register sequence and address/TE setup. `enable()` packs and transmits the DSC PPS before sleep-out and display-on.

## Control flow
Probe allocates panel and DSC config, gets regulators and reset GPIO, sets four-lane RGB888 DSI with LPM/non-continuous clock, creates a 0-4095 raw backlight, adds the panel, and attaches. `prepare()` enables regulators, toggles reset, runs vendor on-sequence, and enables DSI compression mode. `enable()` validates that DSC is attached, sends PPS, exits sleep, waits 120 ms, turns display on, and waits 20 ms. `disable()` sends display-off and sleep-in with waits. `unprepare()` clears LPM, asserts reset, and disables regulators. `get_modes()` uses fixed-mode helper.

## Dependencies
The driver depends on DRM panel/modes/probe helper, MIPI DSI, DRM DSC and DSC PPS helper APIs, GPIO, regulators, backlight, OF match data, and DCS definitions.

## Integration points
The DSI driver matches `visionox,r66451`. The host must support DSC and consume `dsi->dsc`. DRM receives a fixed 1080x2340 mode; physical dimensions are currently zero. The panel backlight sends standard DCS brightness.

## Risks
Compression mode is enabled in `prepare()` before PPS is sent in `enable()`, so host sequencing must match this callback split. `visionox_r66451_off()` only clears LPM; standard display-off/sleep-in occurs in `disable()`, making callback ordering important. The mode has zero physical dimensions. The long vendor sequence and DSC parameters need panel/host hardware validation.

## Test/build signals
Build with MIPI DSI, DRM DSC helpers, backlight, GPIO, regulator, and DRM panel support. Runtime checks should confirm DSC PPS transmission, compression mode enablement, correct fixed mode, DSI host DSC compatibility, brightness range, and prepare/enable/disable/unprepare ordering.
