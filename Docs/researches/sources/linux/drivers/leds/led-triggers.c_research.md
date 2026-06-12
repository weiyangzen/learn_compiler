# Research: sources/linux/drivers/leds/led-triggers.c

## Purpose
This file implements the LED trigger core. It manages trigger registration, sysfs trigger selection, default trigger binding, and helper APIs that let kernel events set brightness or blinking on all LEDs attached to a trigger.

## Important APIs/Data Structures
The private trigger registry is `trigger_list` protected by `triggers_list_lock`. Each `struct led_trigger` maintains an RCU-visible `led_cdevs` list and a spinlock. Public APIs include `led_trigger_register()`, `led_trigger_unregister()`, `devm_led_trigger_register()`, `led_trigger_set()`, `led_trigger_remove()`, `led_trigger_event()`, `led_mc_trigger_event()`, `led_trigger_blink()`, and simple trigger register/unregister helpers.

## Control Flow
Sysfs writes handle `none`, `default`, or a named trigger. `led_trigger_set()` removes any current trigger, synchronizes RCU visibility, cancels pending brightness work, stops software blink, removes trigger attribute groups, calls deactivate, then attaches the new trigger, activates it, adds attributes, and emits a uevent. Registering a trigger checks name/type collisions, adds it to the global list, and applies it to LEDs waiting for that default trigger.

## Dependencies
It depends on the LED class global list, RCU, rwsems, spinlocks, sysfs binary attributes, memory helpers, module autoloading, and LED core brightness/blink functions.

## Integration Points
`led-class.c` exposes the trigger sysfs file and calls default trigger setup during LED registration. Trigger providers register through this file; event producers call the exported trigger event helpers.

## Risks
Lock ordering is important: trigger list locks nest outside per-LED trigger locks. Activation failure paths must remove RCU list entries and reset brightness. Very large trigger lists require the binary sysfs read path.

## Test/Build Signals
Build coverage requires `CONFIG_LEDS_TRIGGERS`. Runtime signals include correct trigger list formatting, default trigger autoload requests, trigger attribute add/remove, uevent emission, and stable RCU fanout under trigger unregister.
