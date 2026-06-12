# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_reset.h

## Purpose
`intel_reset.h` declares the public reset, wedging, synchronization, and watchdog APIs used by GT, engine, request, and error-handling code.

## Important APIs/Data Structures
- GT lifecycle: `intel_gt_init_reset()` and `intel_gt_fini_reset()`.
- Error/reset entry points: `intel_gt_handle_error()`, `intel_gt_reset()`, `intel_engine_reset()`, `__intel_engine_reset_bh()`, and `__i915_request_reset()`.
- Reset capability probes: `intel_has_gpu_reset()` and `intel_has_reset_engine()`.
- Locking: `intel_gt_reset_trylock()`, `intel_gt_reset_lock_interruptible()`, and `intel_gt_reset_unlock()`.
- Wedging: `intel_gt_set_wedged()`, `intel_gt_unset_wedged()`, terminal wedged checks, and init/fini wedged markers.
- `struct intel_wedge_me` and `intel_wedge_on_timeout()` implement scoped delayed wedging for hung reset operations.

## Control Flow
Consumers call reset-lock helpers around sections that must not race with global reset. Hang paths call engine or GT reset entry points, while request reset code marks individual requests guilty or innocent. Long reset operations can use `intel_wedge_on_timeout()` to schedule automatic wedging if recovery stalls.

## Dependencies
The header includes compiler/types/SRCU, engine types, and reset types. It forward-declares requests, engines, GT, and GuC structures.

## Integration Points
`intel_gtt.h` includes this header for reset-related VM interactions. Engine hangcheck, request completion, GT init/fini, display reset, and GuC reset code use these declarations. User-facing error handling flows through `intel_gt_handle_error()`.

## Risks
Reset locks must be paired and SRCU tags must be released exactly once. Calling reset functions from the wrong context can violate sleep/local-bh assumptions. Wedged-on-init/fini states are intentionally unrecoverable and must not be cleared by normal unwedging.

## Test/Build Signals
Build coverage comes from GT, engine, request, and reset implementation files. Runtime validation includes hangcheck selftests, engine reset recovery, and no leaked reset SRCU locks.
