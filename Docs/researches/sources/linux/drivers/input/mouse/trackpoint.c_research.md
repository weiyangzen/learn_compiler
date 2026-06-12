# Research: sources/linux/drivers/input/mouse/trackpoint.c

## Purpose

This file implements IBM/compatible TrackPoint PS/2 support. It identifies TrackPoint variants, configures tunable device registers, exposes sysfs attributes for sensitivity and feature toggles, handles reconnect synchronization, and sets pointing-stick input properties.

## Important APIs/Data Structures

- `trackpoint_detect()` is the public detection/setup entry point used by psmouse.
- `struct trackpoint_data` from `trackpoint.h` is stored in `psmouse->private` and tracks variant, firmware, tunable numeric settings, and boolean toggles.
- `struct trackpoint_attr_data` maps sysfs attributes to `trackpoint_data` offsets, TrackPoint command/register numbers, masks, inversion rules, and power-on defaults.
- `trackpoint_read()`, `trackpoint_write()`, `trackpoint_toggle_bit()`, and `trackpoint_update_bit()` implement register-oriented PS/2 command access.
- Attribute macros `TRACKPOINT_INT_ATTR` and `TRACKPOINT_BIT_ATTR` define psmouse sysfs attributes with shared show/store logic.

## Control Flow

- `trackpoint_start_protocol()` sends `TP_READ_ID`, accepts known variant IDs, and returns variant/firmware bytes.
- On setup, `trackpoint_detect()` allocates private data, applies defaults, records variant/firmware, sets psmouse vendor/name and reconnect/disconnect callbacks, reads extended button information for IBM devices, and exposes middle-button capability when available.
- IBM variants attempt a power-on reset; if reset is unavailable or the device is non-IBM, `trackpoint_sync()` writes current defaults/settings to the device.
- Sysfs stores parse numeric or boolean values, update cached state, and immediately write or toggle the corresponding TrackPoint register.
- Reconnect restarts the protocol, optionally power-on-resets IBM devices, and synchronizes cached settings back into hardware.

## Dependencies

- Depends on psmouse, libps2, serio device objects, Linux input core, sysfs attribute groups, and kernel string/parsing helpers.
- Uses constants and `struct trackpoint_data` from `trackpoint.h`.
- Uses `psmouse->ps2dev.serio->firmware_id` to decide whether double-tap can be enabled for certain Lenovo PNP IDs.

## Integration Points

- The psmouse core calls `trackpoint_detect()` during protocol probing.
- Sysfs attributes are added to the serio device using the psmouse attribute mechanism and removed on disconnect.
- Input integration marks devices with `INPUT_PROP_POINTER` and `INPUT_PROP_POINTING_STICK`, and may add `BTN_MIDDLE`.
- Some non-IBM variants expose only a reduced attribute set; visibility is filtered dynamically by `trackpoint_is_attr_visible()`.

## Risks

- Toggle registers only accept addresses in a narrow range; bad command constants or masks can make the pointing stick unusable.
- Attribute writes update cached state before hardware write completion, so error paths can leave cache and device diverged.
- Power-on reset changes all settings; reconnect must correctly detect reset state before deciding which values to rewrite.
- Double-tap enablement relies on firmware ID string matching and a deny list, so PNP coverage gaps can enable unsupported behavior.

## Test/Build Signals

- Build signal: psmouse attribute macros, libps2 commands, and TrackPoint constants compile together.
- Probe signal: logs include variant vendor, firmware byte, and button counts.
- Runtime signal: sysfs attributes appear with variant-appropriate visibility and changing them affects pointer behavior.
- Reconnect signal: settings persist after suspend/resume or serio reconnect, and non-IBM variants still probe with limited features.
