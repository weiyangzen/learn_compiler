# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_tlb.c

## Purpose
`intel_tlb.c` implements full GT TLB invalidation. It chooses GuC-assisted invalidation when available, otherwise programs engine MMIO invalidation registers, waits for completion, and records completion through a seqcount barrier.

## Important APIs/data structures
- `intel_gt_invalidate_tlb_full(struct intel_gt *gt, u32 seqno)` is the public invalidation entry.
- `intel_gt_init_tlb()` initializes the invalidation mutex and seqcount.
- `intel_gt_fini_tlb()` destroys the mutex.
- Internal helpers include `mmio_invalidate_full()`, `wait_for_invalidate()`, and `tlb_seqno_passed()`.

## Control flow
The public invalidation path exits for mock GTs, wedged GTs, or already-passed full invalidation barriers. If the GT is awake, it locks `gt->tlb.invalidate_lock`, rechecks the barrier, then either calls `intel_guc_invalidate_tlb_engines()` when GuC invalidation is supported and ready, or performs MMIO invalidation. Afterward it calls `write_seqcount_invalidate()` to advance the full-invalidation sequence.

The MMIO path forcewakes all GT domains, locks MCR access, locks uncore to serialize with GT reset, iterates awake engines, writes each engine's request bit through MCR or regular MMIO, records the awake engine mask, applies a Gen12 OA TLB invalidation workaround on affected platforms, unlocks, waits for each invalidation done bit, and drops forcewake with delayed put.

## Dependencies
The file depends on i915 device macros, OA register definitions, engine PM state, GT MCR helpers, GT PM wakerefs, GT logging, GT register definitions, GuC APIs, uncore forcewake/MMIO, and seqcount/mutex state stored in `struct intel_gt`.

## Integration points
Address-space invalidation paths call `intel_gt_invalidate_tlb_full()` with a sequence number. The function integrates with GuC when available, engine-specific `engine->tlb_inv` register descriptions, GT runtime PM, and reset serialization through `uncore->lock`.

## Risks
Invalidating only awake engines assumes sleeping engines do not need immediate invalidation. The seqno logic only skips if a later full invalidation barrier has passed, so callers must use even/odd sequence conventions correctly. MCR vs non-MCR register access must match the engine descriptor. The OA workaround is platform-specific and tied to affected Gen12 devices.

## Test/build signals
Under `CONFIG_DRM_I915_SELFTEST`, the file includes `selftest_tlb.c`. Runtime diagnostics include ratelimited GT errors if an engine TLB invalidation does not complete within the timeout.
