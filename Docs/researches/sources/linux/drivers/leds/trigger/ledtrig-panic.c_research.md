# Research: sources/linux/drivers/leds/trigger/ledtrig-panic.c

## Purpose
This trigger marks LEDs that should blink during kernel panic handling.

## Important APIs/Data Structures
The file stores a global `struct led_trigger *trigger`, registers a panic notifier, and installs `panic_blink` behavior through `led_panic_blink()`. `led_trigger_set_panic()` marks selected LED class devices as panic indicators.

## Control Flow
Init registers the `panic` trigger and panic notifier. On panic, the notifier marks trigger users as panic LEDs. The panic blink hook toggles panic-marked LEDs when the kernel panic path calls it.

## Dependencies
It depends on LED trigger APIs, panic notifier support, and the global panic blink mechanism.

## Integration Points
Users or board defaults assign LEDs to the `panic` trigger. Kernel panic handling then blinks those LEDs even if normal scheduling and timers are unavailable.

## Risks
Panic context is highly constrained; only simple brightness toggling is safe. The trigger is built-in-only by Kconfig, so it must be available before panic events. LED drivers must support brightness changes in panic context for reliable indication.

## Test/Build Signals
Build requires `CONFIG_LEDS_TRIGGER_PANIC`. Runtime signals before a real panic are trigger registration and panic flag assignment; full behavior is only validated through controlled panic testing or panic blink instrumentation.
