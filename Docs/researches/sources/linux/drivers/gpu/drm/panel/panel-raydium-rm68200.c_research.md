# Research: sources/linux/drivers/gpu/drm/panel/panel-raydium-rm68200.c

## Purpose
This driver supports Raydium RM68200 MIPI DSI panels. It programs manufacturer command pages for power, GOA timing, and gamma, then exposes a fixed 720x1280 video-mode DSI panel with optional reset and external backlight.

## Important APIs/Data Structures
MCS and GOA macros name manufacturer command pages and registers. `struct rm68200` stores device, DRM panel, optional reset GPIO, and power regulator. `rm68200_dcs_write_buf`, `rm68200_dcs_write_cmd`, `dcs_write_seq`, and `dcs_write_cmd_seq` implement command writes, including one-by-one writes for non-auto-incrementing registers. `rm68200_init_sequence` contains the panel setup.

## Control Flow
Probe allocates the panel, gets optional reset GPIO and `power` regulator, sets 2-lane RGB888 burst video/LPM/non-continuous DSI flags, resolves backlight, adds the panel, and attaches DSI. Prepare enables power, toggles reset if present, sends the init sequence, exits sleep, waits 125 ms, turns display on, and waits 20 ms. Unprepare sends display-off and sleep, waits 120 ms, asserts reset if present, and disables the regulator. Modes are duplicated from a single fixed default mode.

## Dependencies
The file depends on DRM panel/mode APIs, MIPI DSI DCS write helpers, regulator, optional GPIO, and `drm_panel_of_backlight`.

## Integration Points
The OF compatible is `raydium,rm68200`. It integrates as a 2-lane DSI video burst RGB888 panel and publishes one preferred 720x1280 mode with physical dimensions.

## Risks
The init sequence writes many undocumented GOA and gamma values, and write helper functions only log errors rather than propagating them during init. Failures after regulator enable in prepare may return without disabling the regulator. The DSI lane count is hard-coded to 2 to match the command sequence's interface assumptions.

## Test/Build Signals
Runtime validation should confirm DSI attach, power/reset timing, visible output after sleep exit, mode enumeration, and external backlight lookup. Build requires DRM MIPI DSI, regulator, GPIO, and backlight support.
