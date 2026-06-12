# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/leds.c

## Purpose
`leds.c` integrates b43legacy GPIO-controlled LEDs with the Linux LED class and mac80211 LED triggers. It maps SPROM LED behavior bytes to TX, RX, radio, and association LED devices or fixed GPIO states.

## Important APIs and Data Structures
- `b43legacy_leds_init()` reads four SPROM GPIO LED descriptors and maps each LED.
- `b43legacy_leds_exit()` unregisters all registered LED class devices.
- `b43legacy_register_led()` and `b43legacy_unregister_led()` manage `struct b43legacy_led`.
- `b43legacy_led_brightness_set()` is the LED subsystem callback.
- Low-level helpers set or clear bits in `B43legacy_MMIO_GPIO_CONTROL` while honoring active-low wiring.

## Control Flow
Initialization builds a four-entry SPROM array from `gpio0..gpio3`. If an entry is `0xFF`, the driver applies hardcoded fallback behavior and vendor-specific tweaks for Compaq and ASUS boards. Otherwise it extracts behavior and active-low flags. `b43legacy_map_led()` either sets a fixed state, creates TX/RX LED devices for activity-like behavior, creates a radio LED, or creates an association LED. Brightness callbacks suppress LED-on state when software or hardware radio state is off.

## Dependencies
The file depends on `b43legacy.h`, `leds.h`, and `rfkill.h`, plus Linux LED class APIs and mac80211 trigger-name helpers. It uses SSB SPROM and boardinfo data for mapping.

## Integration Points
`main.c` calls `b43legacy_leds_init()` during wireless core initialization and `b43legacy_leds_exit()` during core exit. mac80211 drives LED triggers by names returned from `ieee80211_get_*_led_name()`. RF-kill state influences radio LED behavior via `b43legacy_is_hw_radio_enabled()`.

## Risks
Multiple logical triggers can be registered for the same physical GPIO in activity/transfer modes, so brightness callbacks may race semantically even though GPIO writes are spinlocked. SPROM fallback behavior is board-specific and can light the wrong indicator on unknown boards. The brightness callback intentionally checks radio state without full locking, allowing short-lived stale LED state.

## Test/Build Signals
With `CONFIG_B43LEGACY_LEDS=y`, `leds.o` should build and LED class devices named `b43legacy-<wiphy>::tx`, `::rx`, `::radio`, or `::assoc` should appear as applicable. Runtime checks include correct GPIO polarity, LED off on radio disable, and clean unregister on device removal.
