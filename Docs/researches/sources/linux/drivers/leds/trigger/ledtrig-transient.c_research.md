# Research: sources/linux/drivers/leds/trigger/ledtrig-transient.c

## Purpose
This trigger applies a temporary LED state for a configured duration and then restores the opposite state.

## Important APIs/Data Structures
`struct transient_trig_data` stores the target transient state, duration, restore state, timer, and LED pointer. Sysfs attributes are `activate`, `duration`, and `state`.

## Control Flow
Activation allocates per-LED state and initializes a timer. Writing `state` chooses whether the transient active state is on or off. Writing `duration` sets the timer length. Writing `activate` applies the transient state and starts the timer; the timer function restores the non-transient state. Deactivation deletes the timer and frees state.

## Dependencies
It depends on LED trigger APIs, timers, sysfs attributes, and numeric parsing.

## Integration Points
Users select the `transient` trigger to create one-time notification pulses on GPIO/PWM LED hardware without writing custom driver logic.

## Risks
Repeated activation while a timer is active must produce predictable rearming behavior. Duration and state attributes are global to the per-LED trigger instance, so user ordering matters. Timer callbacks race with deactivation unless cancellation is correct.

## Test/Build Signals
Build requires `CONFIG_LEDS_TRIGGER_TRANSIENT`. Runtime signals include trigger attributes, state changes when `activate` is written, and automatic restoration after `duration`.
