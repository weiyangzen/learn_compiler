# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_reset.c

## Purpose
`intel_reset.c` implements i915 GT and engine reset, error handling, request guilt accounting, wedging/unwedging, reset synchronization, and reset-related workarounds. It spans legacy PCI reset paths through Gen6+ engine-domain resets and high-level recovery after hangs.

## Important APIs/Data Structures
- Public reset/error APIs: `intel_gt_handle_error()`, `intel_gt_reset()`, `intel_engine_reset()`, `__intel_engine_reset_bh()`, `intel_gt_reset_all_engines()`, `intel_gt_reset_engine()`, and `intel_reset_guc()`.
- Wedging APIs: `intel_gt_set_wedged()`, `intel_gt_unset_wedged()`, `intel_gt_terminally_wedged()`, `intel_gt_set_wedged_on_init()`, and `intel_gt_set_wedged_on_fini()`.
- Synchronization APIs: `intel_gt_reset_trylock()`, `intel_gt_reset_lock_interruptible()`, and `intel_gt_reset_unlock()`.
- Initialization/teardown: `intel_gt_init_reset()` and `intel_gt_fini_reset()`.
- Internal reset functions select PCI, G33/G4X, ILK, Gen6, Gen8, Gen11, GuC, and mock reset strategies.

## Control Flow
Hang handling first marks guilty/innocent requests and optionally captures error state. `intel_gt_handle_error()` attempts per-engine reset when supported, then escalates to global reset under `I915_RESET_BACKOFF`, blocks concurrent reset users via flags/SRCU, sends uevents, and calls `intel_gt_reset_global()`. Global reset uses a watchdog wedge helper, optionally prepares display reset, then calls `intel_gt_reset()`. GT reset revokes fence mmaps, unwedges previous failures if possible, prepares engines and GuC submission, performs hardware reset with retries/workarounds, restores GGTT fences and GT HW state, resumes engines, and finishes/reset-releases forcewake/PM refs. Failure wedges the GT, cancels inflight work, replaces submit hooks with EIO completion, and taints CI.

## Dependencies
The file depends on display reset/overlay, GEM context accounting, error capture, IRQ suspend/resume, GT/engine PM, GuC/GSC firmware, uncore MMIO, PCI config reset registers, stop/reset wait helpers, breadcrumbs, timelines, SRCU, waitqueues, workqueues, and platform-specific reset-domain registers.

## Integration Points
Engine hangcheck and request code call into reset/error handling. Display reset participates when GPU reset clobbers display. GuC submission and GuC RC paths are prepared/reset/finished here. GGTT is re-enabled and fences restored after reset. User-visible wedged events and uevents are emitted from the global reset flow.

## Risks
Reset ordering is critical: entering RC6 during reset can corrupt power-context state, display IRQs may need suspension, and GuC/GSC firmware has special reset constraints. Concurrent per-engine and global reset flags must not deadlock. Wedging must prevent new submissions while completing existing requests with correct fence errors. Some hardware reset paths are best-effort and can leave the system unrecoverable if retries fail.

## Test/Build Signals
Build validates all platform reset register paths and display/GuC integration. Runtime signals include per-engine reset success, full GT reset recovery, correct error-state capture, user wedged notifications on failure, and no reset-lock stalls. Conditional selftest coverage includes `selftest_reset.c` and `selftest_hangcheck.c`.
