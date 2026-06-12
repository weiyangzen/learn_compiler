# Research: sources/linux/drivers/gpu/drm/panel/panel-truly-nt35597.c

## Purpose
This file implements a dual-DSI DRM panel driver for a Truly NT35597 2K display, used with a Qualcomm SDM845 MTP-style 1440x2560 panel configuration. It manages two DSI input ports, shared power/reset/mode GPIOs, large vendor command tables, and backlight enable/disable hooks.

## Important APIs/data structures
`struct cmd_set` stores up to four command bytes and a size. `struct nt35597_config` stores dimensions, panel name, on-command table, command count, and fixed mode. `struct truly_nt35597` stores the DRM panel, three regulators (`vdda`, `vdispp`, `vdispn`), reset and mode GPIOs, optional backlight, two DSI device pointers, and selected config. `truly_dcs_write()` and `truly_dcs_write_buf()` broadcast commands to both DSI links.

## Control flow
Probe allocates state, reads config match data, finds the second DSI host via graph port 1, registers a secondary DSI device, adds the panel resources, then configures and attaches both DSI devices as four-lane RGB888 video/LPM/non-continuous links. `prepare()` powers on regulators with configured loads, performs reset sequence, sets both DSI links to LPM, sends every vendor command to both links, exits sleep, waits 120 ms, turns display on, and waits 120 ms. `unprepare()` clears both mode flags, sends display-off and sleep-in, then powers off. `enable()` and `disable()` call backlight enable/disable when present. `get_modes()` exposes the fixed 1440x2560 mode.

## Dependencies
The driver depends on MIPI DSI host graph discovery, DRM panel/modes, GPIO, regulator load APIs, pinctrl header availability, OF graph, backlight helpers, and MIPI DCS definitions.

## Integration points
The OF compatible `truly,nt35597-2K-display` selects the config. The master DSI node must provide a graph connection for the second DSI controller. The mode GPIO is driven low for dual-port operation. Both DSI devices are attached and detached by this driver.

## Risks
`truly_dcs_write()` logs per-link failures but returns only the last `ret`, so an earlier DSI failure can be lost if a later write succeeds. If attaching the second DSI fails after the first attach, the error path removes the panel and unregisters the secondary device but does not detach already attached links. The backlight pointer is never initialized from DT in this file, so enable/disable are no-ops unless another path sets it. Large command tables require hardware validation.

## Test/build signals
Build with MIPI DSI, OF graph, regulator, GPIO, and DRM panel support. Runtime validation should include dual-host graph discovery, secondary DSI registration, both DSI attach/detach paths, regulator load changes, reset/mode GPIO levels, command broadcast on both links, and visible 1440x2560 output.
