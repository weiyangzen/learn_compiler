# Research: sources/linux/drivers/gpu/drm/xe/xe_tlb_inval.c

## Purpose
Implements the frontend for Xe TLB invalidation: sequence numbering, dma-fence completion, pending-fence tracking, timeout handling, reset signaling, and batch submission across tiles/GTs.

## Important APIs/Data Structures
Exports GT init, reset, all/GGTT/range/VM invalidation, fence init/wait support, done handler, idle check, tilemask submit, and batch wait helpers. Core structures are `xe_tlb_inval`, `xe_tlb_inval_fence`, `xe_tlb_inval_batch`, and backend `xe_tlb_inval_ops`.

## Control Flow
Initialization sets locks, seqno state, pending list, timeout work, job workqueue, and GuC backend ops. Issue paths initialize or prepare fences, assign wrapped seqnos under `seqno_lock`, add fences to pending list, call backend ops, and signal on backend error. Done handling advances received seqno and signals all completed pending fences. Timeout work flushes backend state and errors old fences.

## Dependencies
Depends on DRM managed cleanup, runtime PM, dma-fence, workqueues, GT state, GuC TLB invalidation backend, forcewake/MMIO headers, tracing, and tile iteration for tilemask submission.

## Integration Points
VM unbind, SVM invalidation, page reclaim, GT reset, and migration scheduling use this frontend while GuC backend code performs the actual hardware/FW invalidation.

## Risks
Seqno wraparound and IRQ/process race handling are subtle; incorrect comparison can miss or prematurely signal fences. Timeout paths must always signal fences and drop runtime PM references to avoid hangs and power leaks.

## Test/Build Signals
Exercise all/GGTT/range invalidations, seqno wrap, invalid done seqno timeout reset, backend errors, GT reset with pending fences, multi-tile tilemask submission, and fence timeout logging.
