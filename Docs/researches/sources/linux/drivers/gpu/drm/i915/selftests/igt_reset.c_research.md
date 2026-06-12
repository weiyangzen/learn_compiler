# Research: sources/linux/drivers/gpu/drm/i915/selftests/igt_reset.c

## Purpose
Provides helpers for coordinating and forcing GT resets during selftests.

## Important APIs/Data Structures
- `igt_global_reset_lock()` / `igt_global_reset_unlock()`: set and clear reset backoff and per-engine reset bits.
- `igt_force_reset()`: wedges then resets a GT and reports whether it recovered.
- Uses `gt->reset.flags`, `gt->reset.queue`, `I915_RESET_BACKOFF`, and `I915_RESET_ENGINE + id`.

## Control Flow
The lock helper waits until global reset backoff can be set, then serializes against each engine reset bit. Unlock clears per-engine bits, clears backoff, and wakes waiters. Force reset marks the GT wedged, invokes `intel_gt_reset()`, and returns true if the GT is no longer wedged.

## Dependencies
Depends on GT/engine iteration, reset flags, wait queues, bit wait/wake helpers, and i915 driver reset APIs.

## Integration Points
Shared by reset-sensitive live selftests that need to block concurrent reset paths or trigger a known reset condition.

## Risks
Incorrect pairing of lock/unlock can block reset progress. Forcing reset changes global device state and can invalidate assumptions in later tests if recovery fails.

## Test/Build Signals
Runtime debug logs show reset flag state. Failure to recover is observed through a false return from `igt_force_reset()` or downstream wedged-GT skips.
