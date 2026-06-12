# Research: sources/linux/drivers/gpu/drm/panel/panel-orisetech-otm8009a.c

## Purpose
This driver supports Orise Tech OTM8009A MIPI DSI panels. It initializes a 480x800 RGB888 DSI video panel, exposes 50 Hz and 60 Hz modes, controls power/reset sequencing, and registers a DSI-based backlight.

## Important APIs/Data Structures
The MCS register macros name manufacturer command set addresses. `struct otm8009a` stores device, DRM panel, backlight device, optional reset GPIO, regulator, and prepared state. `dcs_write_cmd_at` writes an address-shift command then the target MCS command. `otm8009a_init_sequence` contains the panel's power, GOA, gamma, pixel format, sleep-exit, and display-on sequence.

## Control Flow
Probe allocates the DSI panel, gets optional reset and `power` regulator, sets 2-lane RGB888 burst video DSI flags, registers a raw backlight, adds the panel, and attaches DSI. Prepare enables the regulator, toggles reset if present, runs the full initialization sequence, and marks the panel prepared. Enable turns on backlight. Disable disables backlight, sends display-off and sleep commands, and waits 120 ms. Unprepare asserts reset if present, disables regulator, and clears prepared state.

## Dependencies
The driver depends on DRM panel and MIPI DSI APIs, MIPI DCS helpers, regulator, optional GPIO, and the backlight subsystem.

## Integration Points
The compatible string is `orisetech,otm8009a`. The panel uses `DRM_MODE_CONNECTOR_DSI`, two DSI lanes, RGB888, video burst, LPM commands, and non-continuous clock. The internal backlight update path writes 8-bit brightness via DCS rather than using the generic 16-bit brightness helper.

## Risks
The MCS sequence includes undocumented commands and assumes portrait 480x800 addressing. `otm8009a_backlight_update_status` returns `-ENXIO` if brightness is changed before prepare. If init sequence fails during prepare, regulator cleanup is not performed in that function.

## Test/Build Signals
Runtime checks should include DSI attach, successful init sequence, both 50 Hz and 60 Hz modes with the first preferred, backlight updates only after prepare, and clean sleep/off behavior. Build requires backlight and DRM MIPI DSI support.
