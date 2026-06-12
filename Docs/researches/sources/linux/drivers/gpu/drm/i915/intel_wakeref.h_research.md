# Research: sources/linux/drivers/gpu/drm/i915/intel_wakeref.h

## Purpose
Declares i915 wakeref types and inline helpers for reference-counted resource activation tied to runtime PM.

## Important APIs/data structures
Defines `intel_wakeref_t`, `struct intel_wakeref_ops`, `struct intel_wakeref`, `struct intel_wakeref_lockclass`, and `struct intel_wakeref_auto`. Inline helpers cover get, put, async/delayed put, active checks, explicit locking, idle waits, debug tracking, and auto delay setup.

## Control flow
Fast paths increment or decrement the atomic count. Slow paths call implementation functions on first get or final put. `intel_wakeref_put_delay()` encodes async and delay flags into a single unsigned long.

## Dependencies
Uses Linux atomics, bitfield helpers, lockdep, mutexes, refcounting, ref tracker, timers, and workqueues. It forward declares runtime PM and DRM printer types.

## Integration points
Included by runtime PM and any subsystem using wakeref-managed activation. Debug helpers integrate with `ref_tracker_dir`.

## Risks
`intel_wakeref_is_active()` checks the stored runtime PM cookie, not merely the atomic count, so intermediate first/last transitions matter. Calling raw `__intel_wakeref_get()` is valid only when already held.

## Test/build signals
`CONFIG_DRM_I915_DEBUG` changes misuse from compile-elided checks to BUGs. Ref tracker output and idle waits help diagnose leaks and stuck final puts.
