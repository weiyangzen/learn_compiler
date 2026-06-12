# Research: sources/linux/drivers/gpu/drm/panel/panel-newvision-nv3051d.c

## Purpose
This MIPI-DSI DRM panel driver supports NewVision NV3051D-based handheld panels used by Anbernic and Powkiddy devices. It uses a common init sequence with per-compatible mode lists and DSI mode flags.

## Important APIs/data structures
`struct nv3051d_panel_info` stores mode arrays, physical size, bus flags, and DSI mode flags. `struct panel_nv3051d` holds device, DRM panel, reset GPIO, selected info, and `vdd` regulator. `panel_nv3051d_init_sequence()` contains a large vendor DCS register script. `panel_nv3051d_funcs` exposes prepare, unprepare, and get_modes.

## Control flow
`panel_nv3051d_probe()` allocates a DSI panel, selects match data, gets optional reset and required `vdd`, configures four-lane RGB888 DSI from `panel_info`, attaches backlight, adds panel, and attaches DSI. `prepare()` enables power, toggles reset, runs the init sequence, exits sleep, waits 200 ms, and turns display on. `unprepare()` sends display-off, sleep-in, asserts reset, and disables power. Remove and shutdown call unprepare/disable before DSI detach.

## Dependencies
The driver depends on DRM panel/mode APIs, MIPI DSI DCS helpers, a `vdd` regulator, optional reset GPIO, optional DT backlight, and media/bus flag definitions.

## Integration points
It binds to `anbernic,rg351v-panel`, `anbernic,rg353p-panel`, and `powkiddy,rk2023-panel`. The RG variants expose three refresh modes, while RK2023 exposes one mode.

## Risks
The init sequence is vendor-supplied and shared across variants, so panel-specific differences are only represented in timings and DSI flags. Multi-mode panels do not mark one preferred unless there is only one mode. Shutdown invokes unprepare then disable, while disable is not implemented in the panel funcs, so that second call is effectively inert through DRM core behavior.

## Test/build signals
Signals include all compatibles selecting expected mode arrays, no DSI init errors, stable 60/100/120 Hz modes where present, correct bus flags, successful backlight discovery, and clean remove/shutdown poweroff.
