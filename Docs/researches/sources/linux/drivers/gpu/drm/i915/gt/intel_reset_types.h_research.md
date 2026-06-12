# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_reset_types.h

## Purpose
`intel_reset_types.h` defines the persistent reset state embedded in `struct intel_gt`.

## Important APIs/Data Structures
- `struct intel_reset` stores reset flags, a mutex for wedging/unwedging, a waitqueue for reset completion, and an SRCU domain for reset backoff protection.
- Flag bits include `I915_RESET_BACKOFF`, per-engine `I915_RESET_ENGINE`, `I915_WEDGED_ON_INIT`, `I915_WEDGED_ON_FINI`, and `I915_WEDGED`.

## Control Flow
`intel_gt_init_reset()` initializes the mutex, waitqueue, SRCU, and starts the GT wedged until initialization finishes elsewhere. Reset paths set `I915_RESET_BACKOFF` for global reset, set per-engine bits for engine reset exclusion, set wedged bits on unrecoverable failure, and wake waiters after reset completion.

## Dependencies
The header depends on Linux mutex, waitqueue, and SRCU primitives.

## Integration Points
`intel_reset.c` owns all state transitions. Submission paths and reset-lock users inspect flags through helper APIs, while terminal wedged checks wait on the queue. The bit allocation must leave room for all engine reset bits below the wedged-on-init/fini/wedged bits.

## Risks
Flag bit collisions would corrupt reset synchronization. Waiters depend on wakeups after clearing backoff bits. SRCU prevents clobbered-resource users from racing global reset, so missing lock/unlock pairs can either deadlock or allow unsafe access during reset.

## Test/Build Signals
Build coverage comes from reset and GT type users. Runtime signals include correct reset exclusion, wakeups after global reset, and wedged-state transitions during hangcheck tests.
