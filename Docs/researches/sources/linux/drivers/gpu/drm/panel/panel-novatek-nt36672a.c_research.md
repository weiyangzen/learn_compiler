# Research: sources/linux/drivers/gpu/drm/panel/panel-novatek-nt36672a.c

## Purpose
This driver supports MIPI DSI panels using the Novatek NT36672A display IC, specifically the Tianma FHD+ video panel used by Xiaomi/Poco F1 variants. It provides a fixed 1080x2246 video mode, panel power sequencing, vendor command tables, and external backlight integration.

## Important APIs/Data Structures
`struct nt36672a_panel_cmd` stores two-byte command/parameter pairs. `struct nt36672a_panel_desc` packages the mode, size, DSI parameters, and split on/off command arrays. `struct nt36672a_panel` holds the `drm_panel`, DSI link, descriptor, bulk regulators (`vddio`, `vddpos`, `vddneg`), and reset GPIO. Key functions are `nt36672a_send_cmds`, `nt36672a_panel_power_on`, `nt36672a_panel_prepare`, `nt36672a_panel_unprepare`, and `nt36672a_panel_get_modes`.

## Control Flow
Probe allocates the panel, gets match data, configures DSI lanes/format/mode flags from the descriptor, initializes regulators/reset/backlight in `nt36672a_panel_add`, adds the panel, and attaches DSI. Prepare enables all supplies, applies a long reset sequence, sends the first command group, exits sleep, waits, turns display on, sends the second command group, and delays again. Unprepare sends descriptor off commands, deliberately clears accumulated DSI errors before continuing through display-off/sleep, waits for DCS timing requirements, and powers off regulators.

## Dependencies
The implementation depends on DRM panel and mode helpers, MIPI DSI multi-context DCS writes, GPIO, pinctrl header inclusion, regulator bulk APIs, OF match data, and `drm_panel_of_backlight`.

## Integration Points
The only OF match is `tianma,fhd-video`, bound to `tianma_fhd_video_panel_desc`. The DSI host sees 4 lanes, RGB888, video burst/HSE/non-continuous-clock/LPM flags. Backlight is provided by a device-tree backlight rather than a DCS backlight device.

## Risks
The reset timing uses 200 ms waits due to white-screen issues noted in comments, so shortening it is risky without hardware validation. The vendor command arrays are large and mostly magic values. Error handling in prepare resets GPIO low on accumulated failure but leaves regulators enabled unless the failure originated in power-on through `accum_err`.

## Test/Build Signals
Build signals include successful compilation with DRM MIPI DSI and regulator bulk support. Runtime validation should verify regulator load names, reset polarity, DSI attach, one preferred 1080x2246 mode, external backlight binding, and clean unprepare after command failures.
