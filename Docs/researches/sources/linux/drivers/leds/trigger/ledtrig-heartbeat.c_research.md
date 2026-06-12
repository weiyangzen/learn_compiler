# Research: sources/linux/drivers/leds/trigger/ledtrig-heartbeat.c

## Purpose
This trigger blinks an LED in a heartbeat-like pattern whose frequency reflects the 1-minute system load average.

## Important APIs/Data Structures
`struct heartbeat_trig_data` stores the timer, phase, period, and invert flag. The trigger exposes an `invert` sysfs attribute and uses reboot/panic notifiers to stop normal heartbeat behavior.

## Control Flow
Activation allocates per-LED state and starts a timer. The timer function advances through heartbeat phases, computes timing from load average, updates brightness, and re-arms itself. Deactivation deletes the timer and frees state. Panic and reboot notifiers adjust global flags so heartbeat timers stop or change behavior during critical shutdown paths.

## Dependencies
It depends on LED trigger APIs, timers, load average access, reboot notifier, panic notifier, and sysfs trigger attributes.

## Integration Points
LED users select the `heartbeat` trigger through sysfs or default trigger properties. It is hardware-independent and writes via LED class brightness helpers.

## Risks
The visual rate is tied to load average and may not reflect short spikes. Panic/reboot notifier ordering can affect whether LEDs are left in a visible state. Inversion changes all phase brightness decisions.

## Test/Build Signals
Build requires `CONFIG_LEDS_TRIGGER_HEARTBEAT`. Runtime signals include the `heartbeat` trigger, `invert` attribute, and blink rate changes as system load changes.
