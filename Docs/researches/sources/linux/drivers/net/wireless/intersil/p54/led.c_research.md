# Research: sources/linux/drivers/net/wireless/intersil/p54/led.c

## Purpose
This file implements optional LED class integration for p54 devices. It registers software-controlled LEDs for association, TX, RX, and radio state, translates LED trigger activity into a firmware LED bitmask, and schedules delayed blink updates.

## Important APIs/data structures
Public APIs are `p54_init_leds()` and `p54_unregister_leds()`. Local helpers include `p54_update_leds()`, `p54_led_brightness_set()`, and `p54_register_led()`. The main data structure is `struct p54_led_dev`, embedded in `struct p54_common` when `CONFIG_P54_LEDS` is enabled.

## Control flow
`p54_init_leds()` initializes delayed work and registers four LED class devices using mac80211 default trigger names. Brightness changes increment a per-LED toggle counter and queue delayed work. `p54_update_leds()` sets or clears bits in `priv->softled_state`, computes a blink delay based on toggle frequency, calls `p54_set_leds()` to send the firmware command, and reschedules itself while a trigger is still active. `p54_unregister_leds()` unregisters active LEDs and cancels delayed work.

## Dependencies
The file depends on LED class support, mac80211 LED trigger helpers, delayed work, p54 common state, and `p54_set_leds()` from firmware I/O.

## Integration points
`p54_register_common()` initializes LEDs after successful hardware registration, and `p54_unregister_common()` tears them down. `main.c` also resets `softled_state` on start/stop.

## Risks
LED updates are skipped when the device mode is unspecified, so state transitions must reset software LED bits cleanly. Registration errors can leave a partially registered set, making common unregister paths important. Firmware LED command failures are rate-limited but not fatal.

## Test/build signals
Build signals require `CONFIG_P54_LEDS` and compatible LED class/mac80211 LED settings. Runtime signals include LED class devices named `p54-<wiphy>::assoc`, `tx`, `rx`, and `radio`, plus firmware LED updates without repeated error logs.
