# Research: sources/linux/drivers/leds/led-class.c

## Purpose
This file provides the main Linux LED class device implementation. It creates `/sys/class/leds`, registers and unregisters LED devices, handles common brightness sysfs attributes, lookup APIs, suspend/resume, name composition, and devres-managed registration.

## Important APIs/Data Structures
Important globals are the `leds_class`, ordered `leds_wq`, `leds_lookup_list`, and the exported LED list from `led-core.c`. Public APIs include `led_classdev_register_ext()`, `led_classdev_unregister()`, `devm_led_classdev_register_ext()`, `led_get()`, `devm_led_get()`, `devm_of_led_get()`, `led_add_lookup()`, and `led_remove_lookup()`.

## Control Flow
Class initialization creates an ordered workqueue and registers the class at `subsys_initcall`. Registration composes or deduplicates a LED name, creates the class device and attributes, initializes locks/work/timers through `led_init_core()`, adds the LED to the global list, and applies the default trigger. Unregistration removes triggers, stops blinking, optionally turns the LED off, flushes work, removes optional hardware-change sysfs state, unregisters the device, and removes the LED from the list.

## Dependencies
It depends on the LED core, triggers when enabled, device class/sysfs infrastructure, OF and fwnode lookup, module reference counting, spinlocks, mutexes, and PM callbacks.

## Integration Points
Every LED provider in this group ultimately registers through this class. LED consumers resolve providers through DT `leds` phandles or lookup entries.

## Risks
Name collision handling can silently append suffixes unless `LED_REJECT_NAME_CONFLICT` is set. Registration/unregistration ordering must keep sysfs, trigger, workqueue, and global-list lifetimes consistent. Lookup APIs assume provider module references can be safely acquired.

## Test/Build Signals
The included KUnit test in `led-test.c` exercises registration, collision naming, and lookup. Runtime validation includes brightness sysfs reads/writes, trigger default application, suspend/resume brightness restoration, and clean unregister with no pending work.
