# Research: sources/linux/drivers/gpu/drm/panel/panel-novatek-nt35950.c

## Purpose
This file implements a DRM MIPI-DSI driver for panels using the Novatek NT35950 DriverIC, currently the Sharp LS055D1SX04. It supports a dual-DSI topology and mode-dependent compression/scaler/display-output programming.

## Important APIs/data structures
`struct nt35950` stores the DRM panel, connector pointer, up to two DSI devices, four regulators, reset GPIO, descriptor, current mode index, and last manufacturer command page. `struct nt35950_panel_mode` combines a `drm_display_mode` with SRAM, video-mode, scaler, compression, and SPR controls. `struct nt35950_panel_desc` describes model name, secondary DSI registration info, mode data, dual-DSI status, lanes, and mode count.

## Control flow
`nt35950_probe()` allocates the panel, initializes regulators and validates supported voltages, gets reset GPIO, optionally discovers and registers a secondary DSI device from OF graph endpoint 1, attaches backlight, adds the panel, configures and attaches each DSI, then drives reset low. `prepare()` enables regulators in a specific order, resets the panel, and calls `nt35950_on()`. `nt35950_on()` determines the active mode from the connector/CRTC state, enters LPM, selects CMD2 pages, configures compression/scaler/display output, enables TE and SPR, injects black image, exits sleep, turns display on, and leaves LPM. `unprepare()` turns off, resets low, and disables regulators.

## Dependencies
The file depends on DRM connector/CRTC mode matching, MIPI DSI multi-device APIs, OF graph remote-node lookup, regulator bulk APIs, reset GPIO, and DT backlight.

## Integration points
It binds to `sharp,ls055d1sx04`, registers as `panel-novatek-nt35950`, and exposes one DSI panel across two DSI hosts when `is_dual_dsi` is true.

## Risks
Dual-DSI attach cleanup is partial: if attach fails after `drm_panel_add()`, panel removal is not done on that error path. `nt35950_on()` unconditionally touches `nt->dsi[1]`, which relies on the only descriptor being dual-DSI. Mode detection depends on connector state being available. DSC-capable high-resolution mode is noted as TODO.

## Test/build signals
Signals include secondary DSI host discovery/defer behavior, all four regulator voltage checks, dual attach/detach, reset timing, fixed 1080x1920 mode exposure, mode-dependent command programming, and clean unprepare from active display state.
