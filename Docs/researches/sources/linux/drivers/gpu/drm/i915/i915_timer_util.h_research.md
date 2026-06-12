# Research: sources/linux/drivers/gpu/drm/i915/i915_timer_util.h

## Purpose
`i915_timer_util.h` declares i915 timer helpers and inline predicates for the zero-expires timer convention.

## Important APIs/data structures
It declares `cancel_timer()` and `set_timer_ms()`. Inline helpers are `timer_active(const struct timer_list *t)`, which reads `t->expires`, and `timer_expired(const struct timer_list *t)`, which returns active but not pending.

## Control flow
Callers can test whether a timer is active, determine whether it has expired, cancel it, or program it in milliseconds. The implementation ensures active timers avoid an `expires` value of zero.

## Dependencies
It includes Linux timer definitions and `asm/rwonce.h` for `READ_ONCE()`.

## Integration points
The header is intended for i915 timeout/watchdog-style code that needs cheap status checks without additional state fields.

## Risks
The predicates are only valid if all state transitions use the matching helpers or otherwise preserve the zero-expires sentinel. `timer_expired()` is a state observation, not synchronization with a running timer callback.

## Test/build signals
Compilation validates timer API assumptions. Runtime validation is through code paths that set, cancel, and inspect timers with the sentinel convention.
