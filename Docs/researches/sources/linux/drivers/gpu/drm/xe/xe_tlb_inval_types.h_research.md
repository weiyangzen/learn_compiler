# Research: sources/linux/drivers/gpu/drm/xe/xe_tlb_inval_types.h

## Purpose
Defines TLB invalidation frontend state, backend ops, fences, and batch storage.

## Important APIs/Data Structures
`struct xe_tlb_inval_ops` supplies backend callbacks for all/GGTT/PPGTT invalidations, initialization state, flush, and timeout delay. `struct xe_tlb_inval` stores backend private data, device pointer, ops, seqno, locks, received seqno, pending fences, timeout work, and workqueues. `struct xe_tlb_inval_fence` extends dma-fence with TLB client, list link, seqno, and timestamp. `struct xe_tlb_inval_batch` stores one fence per possible GT.

## Control Flow
The frontend initializes a `xe_tlb_inval` per GT, assigns seqnos to `xe_tlb_inval_fence` objects, tracks them in pending lists, and uses backend ops to submit invalidations and calculate timeouts.

## Dependencies
Depends on Linux workqueue and dma-fence APIs plus Xe device constants for maximum tiles/GTs.

## Integration Points
Shared by TLB invalidation frontend, backend GuC code, VM/SVM invalidation callers, and TLB invalidation jobs.

## Risks
Backend ops must be installed and remain valid before issue paths run. Batch capacity assumes maximum GTs equal `XE_MAX_TILES_PER_DEVICE * XE_MAX_GT_PER_TILE`.

## Test/Build Signals
Build catches type agreement between frontend and backend. Runtime tests should cover backend initialization checks, timeout work, and maximum multi-tile batch usage.
