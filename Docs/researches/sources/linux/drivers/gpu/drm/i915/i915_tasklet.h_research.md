# Research: sources/linux/drivers/gpu/drm/i915/i915_tasklet.h

## Purpose
`i915_tasklet.h` provides small tasklet state helpers used by i915 scheduler/submission code to lock, disable, enable, and inspect tasklet execution state.

## Important APIs/data structures
Inline APIs are `tasklet_lock()`, `tasklet_is_locked()`, `__tasklet_disable_sync_once()`, `__tasklet_is_enabled()`, `__tasklet_enable()`, and `__tasklet_is_scheduled()`. They operate on Linux `struct tasklet_struct` state bits and count fields.

## Control flow
`tasklet_lock()` busy-waits on `tasklet_trylock()` with `cpu_relax()`. Disable increments the count and waits for unlock only on the first disable. Enable decrements and reports when the count reaches zero. State helpers test run/scheduled bits or count.

## Dependencies
It includes Linux interrupt/tasklet definitions.

## Integration points
`i915_scheduler.h` uses `tasklet_lock()` and unlock routines to serialize scheduler-engine active sections while bottom halves are disabled.

## Risks
These helpers are low-level and can spin if used from the wrong context. Count imbalance can leave tasklets permanently disabled or enabled too early.

## Test/build signals
Build validates kernel tasklet API availability. Runtime signals include lockdep/tasklet behavior in scheduler submission paths and absence of tasklet recursion races.
