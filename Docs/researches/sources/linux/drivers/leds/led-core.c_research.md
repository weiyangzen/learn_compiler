# Research: sources/linux/drivers/leds/led-core.c

## Purpose
This file contains LED framework core helpers shared by class devices and triggers. It centralizes brightness setting, software blinking, one-shot blinking, multicolor brightness fanout, firmware naming helpers, and default-state parsing.

## Important APIs/Data Structures
It exports `leds_list` and `leds_list_lock`, plus APIs such as `led_init_core()`, `led_set_brightness()`, `led_set_brightness_nosleep()`, `led_set_brightness_sync()`, `led_blink_set()`, `led_blink_set_oneshot()`, `led_blink_set_nosleep()`, `led_stop_software_blink()`, `led_update_brightness()`, `led_compose_name()`, and `led_init_default_state_get()`. State lives mostly inside `struct led_classdev` work flags, timer, work item, brightness fields, and blink delays.

## Control Flow
Brightness requests clamp to `max_brightness`, respect `LED_SUSPENDED`, and choose immediate non-sleeping callbacks or ordered work for blocking callbacks. Software blink is timer-driven: the timer toggles brightness, handles one-shot stop flags, and reschedules itself. `set_brightness_delayed()` serializes off, set, and blink work flags to avoid reordering when triggers rapidly change state. Firmware name composition parses `label`, `color`, `function`, and `function-enumerator`.

## Dependencies
It depends on LED class data structures, fwnode and OF helpers, workqueues supplied by `led-class.c`, timers, rwsems, mutexes, and multicolor support.

## Integration Points
The LED class calls `led_init_core()` during registration. Triggers call brightness and blink helpers. Drivers call synchronous or asynchronous setters according to sleeping constraints.

## Risks
Work flag ordering is subtle, especially LED_OFF requests that must disable hardware blinking. Timer callbacks can run in contexts where sleeping is not allowed, so callback selection matters. Firmware naming errors affect user-visible ABI.

## Test/Build Signals
Build coverage comes from any LED configuration. Runtime signals include stable software blink timing, no brightness-work reordering under rapid trigger changes, correct suspend behavior, valid multicolor updates, and predictable names from firmware properties.
