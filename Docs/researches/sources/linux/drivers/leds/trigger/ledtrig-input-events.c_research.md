# Research: sources/linux/drivers/leds/trigger/ledtrig-input-events.c

## Purpose
This trigger turns LEDs on when input events occur and turns them off after a configurable idle delay, primarily for touch-button or keyboard backlight LEDs.

## Important APIs/Data Structures
The global `input_events_data` object tracks a delayed work item and activity state. `input_events_led_trigger` is the registered trigger. The module parameter `led_off_delay_ms` controls idle timeout.

## Control Flow
Init registers the LED trigger and an input handler. The input handler connects to matching input devices, receives events, and schedules work. The work function drives the trigger on immediately after input activity and off after the idle delay. Exit unregisters both the input handler and trigger.

## Dependencies
It depends on the input subsystem, LED trigger APIs, delayed work, module parameters, and input device ID matching.

## Integration Points
It observes `/dev/input/event*` activity through the input core and drives LEDs selected to the `input-events` trigger. It is global rather than bound to a single input device.

## Risks
Because it reacts to broad input events, unrelated devices can keep LEDs active. The module parameter changes global idle behavior for all users. Correct cleanup must cancel delayed work before unregistering the trigger.

## Test/Build Signals
Build requires `CONFIG_LEDS_TRIGGER_INPUT_EVENTS`. Runtime signals include trigger registration, input handler connections, LED-on after key/touch/mouse activity, and LED-off after `led_off_delay_ms`.
