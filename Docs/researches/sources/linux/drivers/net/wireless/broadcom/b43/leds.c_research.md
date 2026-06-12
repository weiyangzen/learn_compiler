# Research: sources/linux/drivers/net/wireless/broadcom/b43/leds.c

## Purpose
This file implements optional B43 LED integration. It maps SPROM LED behavior values to Linux LED class devices and mac80211 LED triggers, then updates GPIO-backed LED state in response to LED subsystem brightness callbacks and device radio state.

## Important APIs and Data Structures
The implementation operates on `struct b43_led` and `struct b43_leds` from `leds.h`. Public functions are `b43_leds_register`, `b43_leds_unregister`, `b43_leds_init`, `b43_leds_exit`, and `b43_leds_stop`. Internal helpers include GPIO on/off functions, `b43_led_update`, `b43_leds_work`, `b43_led_brightness_set`, `b43_register_led`, `b43_unregister_led`, `b43_map_led`, and `b43_led_get_sprominfo`.

## Control Flow
Registration initializes work and iterates over four SPROM LED entries, mapping behavior to TX/RX/radio/association LED class devices with mac80211 trigger names. Brightness callbacks update an atomic desired state and queue work. Work locks `wl->mutex`, checks the current device is started, and writes GPIO state for each registered LED while forcing LEDs off when the radio is disabled. Initialization synchronizes radio LED state and clears activity LEDs; exit turns off all tracked LEDs; stop prevents new brightness work and cancels pending work.

## Dependencies
The file depends on B43 core MMIO helpers, LED class APIs, mac80211 LED trigger names, SPROM GPIO fields, PCI vendor IDs for fallback quirks, and RF-kill/radio state helpers.

## Integration Points
`b43_wl` owns the LED state and work item. mac80211 exposes trigger names, the LED subsystem invokes brightness callbacks, and B43 hardware GPIO control registers perform the actual LED state changes.

## Risks
Several SPROM behavior values map multiple logical triggers onto one physical LED index, so registration order and `led->wl` existence checks matter. Brightness state reads are intentionally racy and corrected by future work. GPIO writes require the current device to be started and protected by `wl->mutex`. Boards with missing SPROM LED data use hardcoded fallbacks with vendor quirks.

## Test and Build Signals
Build requires `CONFIG_B43_LEDS` and LED class/mac80211 LED support. Runtime signals include LED class devices named `b43-<wiphy>::tx`, `rx`, `radio`, or `assoc`, correct trigger binding, radio LEDs tracking hardware/software radio state, and clean unregister without lingering work.
