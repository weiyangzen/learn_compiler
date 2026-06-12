# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-s6e3fc2x01.c

## Purpose
This file drives Samsung S6E3FC2X01 DDIC panels, specifically the AMS641RW-compatible variant. It manages three supplies, reset, vendor command keys, fixed 1080x2340 timing, display enable/disable, and platform backlight.

## Important APIs/Data Structures
`struct samsung_s6e3fc2x01` stores the DRM panel, DSI device, bulk supplies, and reset GPIO. `s6e3fc2x01_supplies` names `vddio`, `vci`, and `poc`. Macros wrap level 1/2/3 test-key commands. `ams641rw_mode` is the fixed mode, and `samsung_s6e3fc2x01_panel_funcs` implements prepare/enable/disable/unprepare/get_modes.

## Control Flow
Probe gets supplies and reset GPIO, configures four-lane RGB888 burst/noncontinuous/LPM DSI, creates a 0-1023 backlight, adds the panel, and attaches. `prepare()` enables supplies, resets, and runs `s6e3fc2x01_on()`, which sequences test keys, sleep-out, TE, MIC/address/sync/ELVSS settings, power-save control, and vendor payloads. `enable()` sends display-on under level-1 key. `disable()` sends display-off, additional vendor shutdown writes, sleep-in, and a 160 ms wait. `unprepare()` asserts reset and disables supplies.

## Dependencies
The driver depends on DRM MIPI DSI, DRM fixed-mode helper, regulator bulk APIs, GPIO, OF matching, and Linux backlight.

## Integration Points
It binds to `samsung,s6e3fc2x01-ams641rw`. The OF match data references `ams641rw_mode`, although the get-modes path uses the static mode directly.

## Risks
The sequence includes many keyed manufacturer commands, so ordering and key state are critical. Several error paths restore supplies/reset, but shutdown ignores the `s6e3fc2x01_off()` return value. Brightness update clears LPM and only restores it after successful DCS write.

## Test/Build Signals
Build with DRM_MIPI_DSI and BACKLIGHT. Runtime signals include regulator/reset acquisition, DSI attach, fixed 1080x2340 mode, successful prepare/enable split, correct 10-bit brightness writes, and no accumulated errors in long vendor init/shutdown sequences.
