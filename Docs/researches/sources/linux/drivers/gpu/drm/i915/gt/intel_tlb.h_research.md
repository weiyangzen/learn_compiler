# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_tlb.h

## Purpose
`intel_tlb.h` declares GT TLB invalidation lifecycle functions and small seqno helpers.

## Important APIs/data structures
- `intel_gt_invalidate_tlb_full(struct intel_gt *gt, u32 seqno)` requests a full GT TLB invalidation.
- `intel_gt_init_tlb()` and `intel_gt_fini_tlb()` initialize and tear down TLB invalidation state.
- `intel_gt_tlb_seqno()` reads the raw seqcount.
- `intel_gt_next_invalidate_tlb_full()` returns the next odd invalidation barrier value by OR-ing the current seqno with `1`.

## Control flow
The header has no non-inline control flow. Callers obtain or compare invalidation sequence numbers and invoke the implementation to perform an invalidation when needed.

## Dependencies
It includes Linux seqlock/types and `intel_gt_types.h`, because the helpers access `gt->tlb.seqno`.

## Integration points
This header is consumed by address-space, memory-management, and GT code that must order page-table updates against engine TLB state.

## Risks
The seqno helpers expose raw seqcount values; callers must preserve the implementation's convention that a completed full invalidation is represented by a later even sequence after invalidating an odd target.

## Test/build signals
No direct tests are in the header. The implementation includes `selftest_tlb.c` under i915 selftest configuration.
