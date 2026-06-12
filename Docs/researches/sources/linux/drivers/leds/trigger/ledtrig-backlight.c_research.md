# Research: sources/linux/drivers/leds/trigger/ledtrig-backlight.c

## Purpose
This trigger lets LEDs emulate display backlight blank/unblank behavior by turning selected LEDs on or off when backlight blank state changes.

## Important APIs/Data Structures
`struct bl_trig_notifier` stores the LED class device, blank state, old brightness, inversion flag, and list node. A global list and mutex track all activated LEDs. The trigger exports `ledtrig_backlight_blank(bool blank)` for callers that know display blank state.

## Control Flow
Activation allocates a notifier object, stores the current brightness, adds it to the global list, and exposes an `inverted` sysfs attribute. `ledtrig_backlight_blank()` walks the list under mutex and calls `ledtrig_backlight_notify_blank()` to apply the new state. Deactivation removes the per-LED object and restores ownership.

## Dependencies
The file depends on LED trigger APIs, LED class brightness operations, kernel lists, mutexes, and exported symbol use by backlight/display code.

## Integration Points
Display/backlight code can call `ledtrig_backlight_blank()`. LED users select the `backlight` trigger and optionally set `inverted` under the trigger's sysfs attributes.

## Risks
The trigger stores and restores brightness around blanking, so concurrent user brightness changes while blanked can interact unexpectedly. All active LEDs share a global list, so notification cost scales with active trigger users.

## Test/Build Signals
Build requires `CONFIG_LEDS_TRIGGER_BACKLIGHT`. Runtime signals include the `backlight` trigger, `inverted` attribute, and LED state changes when `ledtrig_backlight_blank()` is called by the display path.
