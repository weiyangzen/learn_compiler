# Research: sources/linux/drivers/leds/trigger/ledtrig-activity.c

## Purpose
This trigger drives an LED according to immediate CPU activity, varying brightness and timing to show recent load rather than long-term load average.

## Important APIs/Data Structures
`struct activity_data` stores the per-LED timer, last CPU statistics snapshot, brightness state, and invert flag. The trigger exposes an `invert` sysfs attribute and registers `activity_led_trigger` through module init.

## Control Flow
Activation allocates per-LED state, initializes a timer, records CPU statistics, sets the LED to off or inverted state, and starts periodic sampling. The timer function reads CPU activity deltas, computes the next brightness and delay, updates the LED, and re-arms itself. Reboot and panic notifiers stop normal activity behavior so LEDs do not continue misleading activity signaling during shutdown or panic.

## Dependencies
It depends on LED trigger APIs, timers, CPU time/statistics helpers, notifier chains for reboot and panic, and sysfs trigger attributes.

## Integration Points
Users select the `activity` trigger through LED sysfs. The trigger is independent of specific LED hardware and uses LED class brightness helpers to update the selected LED.

## Risks
Timer-driven sampling can be noisy on tickless or highly idle systems. Panic/reboot handling depends on notifier ordering. The invert flag changes semantics for all future timer updates and must stay synchronized with the current LED state.

## Test/Build Signals
Build requires `CONFIG_LEDS_TRIGGER_ACTIVITY`. Runtime signals are a visible `activity` trigger, an `invert` attribute on activated LEDs, and brightness changes under CPU load that stop on trigger deactivation.
