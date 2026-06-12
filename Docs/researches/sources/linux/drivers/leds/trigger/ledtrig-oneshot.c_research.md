# Research: sources/linux/drivers/leds/trigger/ledtrig-oneshot.c

## Purpose
This trigger provides user-rearmable one-shot LED pulses with configurable on/off delays and optional inversion.

## Important APIs/Data Structures
`struct oneshot_trig_data` stores `invert`, `delay_on`, and `delay_off`. Sysfs attributes are `shot`, `invert`, `delay_on`, and `delay_off`. The trigger uses LED core one-shot blink support.

## Control Flow
Activation allocates state, initializes default pattern delays, and exposes attributes. Writing `shot` calls `led_blink_set_oneshot()` with the current delays and inversion mode. Attribute stores update timing or invert behavior.

## Dependencies
It depends on LED trigger APIs, LED blink helpers, sysfs attributes, and parsing helpers for numeric input.

## Integration Points
Users activate the `oneshot` trigger and write to `shot` to pulse a selected LED. Drivers can also use it as an example of `led_blink_set_oneshot()` integration.

## Risks
Continuous rearming can make it look like a periodic trigger. Delay values must remain valid for the underlying LED blink implementation. Invert changes whether the shot begins from on or off state.

## Test/Build Signals
Build requires `CONFIG_LEDS_TRIGGER_ONESHOT`. Runtime signals include `oneshot` trigger attributes and visible single pulses when `shot` is written.
