# Research: sources/linux/drivers/gpu/drm/panel/panel-novatek-nt35560.c

## Purpose
This driver supports MIPI-DSI panels using the Novatek NT35560 controller, including Sony ACX424AKP and ACX424AKM AMOLED panels. It supports both command and enforced video mode via a device-tree boolean.

## Important APIs/data structures
`struct nt35560_config` stores separate video and command `drm_display_mode` pointers. `struct nt35560` holds the config, DRM panel, supply, reset GPIO, and `video_mode` flag. Backlight control uses `nt35560_set_brightness()` to calculate PWM ratio/divider and write DCS/vendor registers. `nt35560_read_id()` reads DCS ID registers.

## Control flow
`nt35560_probe()` allocates the panel, reads `enforce-video-mode`, selects compatible data, configures two-lane RGB888 DSI with fixed LP/HS rates and mode flags, gets `vddi` and reset GPIO, registers a raw backlight, adds the panel, and attaches DSI. `prepare()` powers on, reads IDs, enables TE, selects DSI via MDDI register, exits sleep, waits 140 ms, turns display on, and turns on peripheral mode if video mode is enforced. `unprepare()` sends display-off and sleep-in, waits, and powers off. `get_modes()` chooses command or video timing based on `video_mode`.

## Dependencies
Dependencies include DRM panel/mode APIs, MIPI DSI DCS read/write helpers, regulator/GPIO APIs, and backlight core.

## Integration points
It binds to `sony,acx424akp` and `sony,acx424akm`. Device tree can force video mode with `enforce-video-mode`; otherwise the driver uses command-mode DSI clocking.

## Risks
The brightness path uses nonstandard one-byte PWM duty programming and vendor page unlock/lock commands. ID reads log unknown panels but do not reject them unless vendor ID is zero. HS/LP rates are inherited from vendor/platform history and may not generalize. Video-mode peripheral turn-on only happens when `video_mode` is true.

## Test/build signals
Runtime signals include successful ID reads, TE enable, MDDI-to-DSI switch, raw backlight updates, correct command/video mode selection, stable sleep/display-on timing, and clean poweroff through reset and `vddi` disable.
