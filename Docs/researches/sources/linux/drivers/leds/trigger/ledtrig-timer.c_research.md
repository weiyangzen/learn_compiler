# Research: sources/linux/drivers/leds/trigger/ledtrig-timer.c

## Purpose
This trigger blinks LEDs with configurable on/off delays using the LED core blink API.

## Important APIs/Data Structures
It exposes `delay_on` and `delay_off` sysfs attributes. `timer_led_trigger` has activate and deactivate callbacks that initialize a default blink pattern and stop blinking on deactivation.

## Control Flow
Activation initializes delays from an existing LED blink pattern if present, otherwise sets defaults, then calls LED blink helpers. Writes to `delay_on` or `delay_off` parse milliseconds and update the LED blink interval. Deactivation calls `led_set_brightness()` to stop trigger-managed blinking.

## Dependencies
It depends on LED trigger APIs, LED blink helpers, sysfs attributes, and numeric parsing.

## Integration Points
Users select the `timer` trigger and configure blink timing via sysfs. Some LED hardware may offload blinking through its LED class blink callbacks.

## Risks
Actual blink timing may differ if the LED driver rounds or offloads delays. Zero or very small delays rely on LED core validation and driver behavior.

## Test/Build Signals
Build requires `CONFIG_LEDS_TRIGGER_TIMER`. Runtime signals include `delay_on` and `delay_off` attributes and visible blinking that updates after attribute writes.
