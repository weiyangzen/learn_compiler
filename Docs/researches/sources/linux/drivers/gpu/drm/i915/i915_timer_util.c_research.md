# Research: sources/linux/drivers/gpu/drm/i915/i915_timer_util.c

## Purpose
`i915_timer_util.c` implements small timer helpers that treat `timer_list.expires == 0` as a canceled/inactive sentinel and provide millisecond timeout setup.

## Important APIs/data structures
Exports are `cancel_timer()` and `set_timer_ms()`. They operate on Linux `struct timer_list` and use inline status helpers from `i915_timer_util.h`.

## Control flow
`cancel_timer()` checks `timer_active()` and returns if already inactive; otherwise it deletes the timer and writes zero to `expires`. `set_timer_ms()` cancels on zero timeout, converts milliseconds to jiffies, uses a compiler barrier before reading `jiffies`, and calls `mod_timer()` with `jiffies + timeout`, substituting 1 if the sum would be zero.

## Dependencies
It includes Linux jiffies and its matching header. The header brings timer and READ/WRITE_ONCE support.

## Integration points
Any i915 code wanting the zero-expires inactive convention can use these helpers rather than open-coding timer state.

## Risks
This abstraction relies on reserving `expires == 0` for canceled timers. Mixing it with raw timer APIs that do not maintain the sentinel can make `timer_active()` unreliable.

## Test/build signals
Build catches timer API changes. Runtime signal is correct active/expired state reporting and no lost-jiffy behavior around timeout calculation.
