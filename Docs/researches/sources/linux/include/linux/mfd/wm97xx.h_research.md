# Research: sources/linux/include/linux/mfd/wm97xx.h

## Purpose
This header defines the small platform-data contract for WM97xx AC97 touchscreen/audio companion devices managed through the MFD layer. It lets board or parent-device code pass the AC97 handle, regmap, and optional battery platform data to WM97xx child drivers.

## Important APIs/Data Structures
`struct wm97xx_platform_data` is the only concrete type. Its `ac97` field points at the AC97 codec object, `regmap` supplies register access, and `batt_pdata` carries battery-monitor configuration.

## Control Flow
The file has no executable control flow. Runtime flow is implied: a parent/board setup path fills `wm97xx_platform_data`, then child drivers consume the pointers during probe.

## Dependencies
The header forward-declares `struct regmap`, `struct wm97xx_batt_pdata`, and `struct snd_ac97` instead of including their full definitions. This keeps inclusion cheap and avoids unnecessary MFD, regmap, and sound subsystem coupling.

## Integration Points
It integrates AC97 codec access with regmap-backed MFD clients and optional battery monitoring. Consumers must include the concrete subsystem headers in implementation files when they dereference these pointers.

## Risks
The structure contains raw pointers with no ownership annotation, so lifetime must be controlled by the parent device. A missing `regmap` or stale `ac97` pointer would fail later in child-driver probe or register access.

## Test/Build Signals
Build coverage comes from drivers that include the header and instantiate `struct wm97xx_platform_data`. There are no inline functions to unit-test; probe-time failures in WM97xx child drivers are the practical signal for bad platform data.
