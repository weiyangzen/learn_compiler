# Research: sources/linux/net/mac80211/led.h

## Purpose

`led.h` provides mac80211 LED helper declarations and no-op fallbacks. It lets the rest of mac80211 call RX/TX blink, association/radio state, trigger allocation/init/exit, throughput trigger updates, and byte accounting without open-coding `CONFIG_MAC80211_LEDS` checks.

## Important APIs/Data Structures

- `MAC80211_BLINK_DELAY` sets the one-shot RX/TX blink duration.
- Inline `ieee80211_led_rx()` and `ieee80211_led_tx()` blink registered RX/TX triggers only when their active counters are nonzero.
- Under `CONFIG_MAC80211_LEDS`, the header declares state, allocation, init, exit, and throughput modifier functions implemented in `led.c`.
- Without LED support, all high-level LED functions become empty inline stubs.
- `ieee80211_tpt_led_trig_tx()` and `ieee80211_tpt_led_trig_rx()` accumulate bytes for throughput LED blinking only when the throughput trigger is active.

## Control Flow

Callers invoke inline helpers from hot paths. When LED support is built, the helpers check atomic active counters and either blink oneshot or add byte counts. When it is not built, code compiles away to no-op stubs.

## Dependencies

The header includes Linux list, spinlock, LED APIs, and `ieee80211_i.h` for `struct ieee80211_local` and trigger fields. It depends on `led.c` for non-inline implementations when LED support is enabled.

## Integration Points

- TX/RX code paths can call `ieee80211_led_tx()`, `ieee80211_led_rx()`, and throughput accounting without depending directly on LED core configuration.
- Interface and hardware lifecycle code calls association, radio, allocation, init, exit, and throughput flag APIs from this header.
- Driver-visible LED name exports are implemented in `led.c`, while this header gives internal mac80211 code a uniform API surface.

## Risks

- Hot-path helpers mutate throughput byte counters without visible locking in this header; correctness relies on the simple counter usage expected by the timer.
- Callers must not assume LED effects exist because all functions may compile to no-ops.
- `local->tpt_led_trigger` is dereferenced only after checking `tpt_led_active`; setup/teardown ordering must preserve that relationship.

## Test/Build Signals

- Build both with and without `CONFIG_MAC80211_LEDS` to validate declarations and stubs.
- Runtime testing should confirm RX/TX blink helpers do nothing when inactive and update LED triggers when active.
- Throughput tests should verify byte counters feed the timer path in `led.c` and remain harmless when no trigger is active.
