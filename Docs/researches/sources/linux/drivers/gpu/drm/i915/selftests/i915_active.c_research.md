# Research: sources/linux/drivers/gpu/drm/i915/selftests/i915_active.c

## Purpose
Provides live selftests and debug helpers for `i915_active`, validating request tracking, retirement callbacks, barriers, and active-fence cleanup behavior.

## Important APIs/data structures
Defines local `struct live_active` embedding `struct i915_active` plus kref and retired flag. Public functions are `i915_active_live_selftests()`, `i915_active_print()`, and `i915_active_unlock_wait()`.

## Control flow
Setup allocates a live active object, acquires it, creates a blocked kernel request on each UABI engine, adds each request to the active tracker, releases the tracker, then commits the submit fence. Tests wait directly, flush GT work, or use active barriers and verify the retire callback ran. Unlock wait flushes active fence callbacks and pending retire work.

## Dependencies
Depends on i915 active/fence APIs, GT engine iteration, software fences, kernel requests, DRM printers, and `igt_flush_test()`.

## Integration points
Registered as live selftests through `i915_active_live_selftests()`. The print/unlock helpers are also diagnostic utilities for broader active tracking code.

## Risks
Tests are skipped on wedged GTs. Active callback manipulation touches fence callback lists and must serialize with fence locks and RCU. Incorrect retirement accounting can leak krefs or leave active counts nonzero.

## Test/build signals
Subtests are `live_active_wait`, `live_active_retire`, and `live_active_barrier`. Failures print active state, count mismatches, missing retire callback, or `igt_flush_test()` errors.
