# Research: sources/linux/net/mac80211/led.c

## Purpose

`led.c` implements optional mac80211 LED trigger support for RX, TX, association, radio state, and throughput-based blinking. It allocates trigger names, registers/unregisters Linux LED triggers, exports trigger-name accessors for drivers, and gates throughput blinking based on radio/connection/work state.

## Important APIs/Data Structures

- `struct ieee80211_local` stores `rx_led`, `tx_led`, `assoc_led`, `radio_led`, `tpt_led`, atomic active counters, and `tpt_led_trigger`.
- `ieee80211_led_assoc()` and `ieee80211_led_radio()` drive solid LED state when triggers are active.
- `ieee80211_alloc_led_names()` and `ieee80211_free_led_names()` manage per-wiphy trigger names.
- `ieee80211_led_init()` and `ieee80211_led_exit()` register and unregister triggers.
- `__ieee80211_get_*_led_name()` accessors export radio, association, TX, and RX trigger names.
- `__ieee80211_create_tpt_led_trigger()` creates the throughput trigger and stores the blink table; `ieee80211_mod_tpt_led_trig()` starts or stops it based on active flags.

## Control Flow

Initialization allocates names before registration. `ieee80211_led_init()` initializes active counters, installs activate/deactivate callbacks for each trigger, registers the named triggers, and cleans up failed names. If a throughput trigger exists, it registers that too.

Basic state changes are simple gates: association and radio helpers first check the active atomic counter, then send `LED_FULL` or `LED_OFF`.

Throughput mode accumulates bytes through helpers declared in `led.h`. `tpt_trig_timer()` runs once per second while active, computes traffic delta in kilobits, finds the matching blink-table entry, and calls `led_trigger_blink()`. `ieee80211_mod_tpt_led_trig()` updates active condition bits and starts/stops the timer depending on whether radio is enabled and requested conditions overlap the driver's wanted flags.

Exit unregisters all registered triggers and frees the throughput trigger allocation.

## Dependencies

The file depends on Linux LED trigger APIs, timers, atomics, allocation helpers, and `ieee80211_i.h` through `led.h`. It also uses exported mac80211 hardware-to-local conversion for driver-visible name accessors.

## Integration Points

- `iface.c` and main hardware lifecycle paths call radio and throughput trigger modifiers when hardware starts, stops, idles, scans, or connects.
- RX/TX paths call inline helpers in `led.h` to blink per-packet LEDs and accumulate throughput bytes.
- Drivers can call exported name helpers to bind hardware LEDs to mac80211 trigger names.

## Risks

- Trigger registration failure nulls names and disables that trigger; callers must tolerate NULL trigger names.
- Throughput trigger state depends on active bit accounting from other files. Missing start/stop bits can leave LEDs stuck off or blinking unexpectedly.
- Timer shutdown uses `timer_delete_sync()`; callers must avoid freeing trigger memory while the timer can run.
- `ieee80211_mod_tpt_led_trig()` warns if the same condition appears in both on and off masks.

## Test/Build Signals

- Build coverage requires `CONFIG_MAC80211_LEDS`; otherwise callers use stubs from `led.h`.
- Runtime signals include trigger registration errors expressed as disabled names and warnings for invalid throughput flag masks.
- Functional checks should exercise LED trigger registration, activation/deactivation counters, assoc/radio state changes, RX/TX blinking, throughput blink-table thresholds, and clean unregister on hardware removal.
