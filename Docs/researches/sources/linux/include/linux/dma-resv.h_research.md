# Research: sources/linux/include/linux/dma-resv.h

## Purpose
This header defines DMA reservation objects, which attach shared and exclusive dma-fence dependencies to buffers and provide wound/wait locking for cross-driver synchronization.

## Important APIs/Data Structures
`enum dma_resv_usage` classifies fences as kernel, write, read, bookkeeping, or none. `struct dma_resv` contains a ww_mutex lock, sequence counter, RCU-protected fence list, and exclusive fence pointer. `struct dma_resv_iter` iterates fences by usage. APIs initialize/finalize, lock/unlock, reserve fence slots, add/replace fences, get/copy fences, test signaled state, set deadlines, and describe contents.

## Control Flow
Buffer owners initialize a reservation object, callers lock it with a `ww_acquire_ctx`, reserve space, add fences for read/write/kernel usage, and unlock. Readers iterate under lock or through unlocked RCU-aware iterators, restarting when the sequence changes.

## Dependencies
It depends on dma-fence, ww_mutex, RCU, sequence counters, and optional lock dependency tracking.

## Integration Points
It is embedded in dma-buf objects and graphics memory objects to coordinate implicit synchronization among importers, exporters, and command submissions.

## Risks
Wound/wait locking must be used consistently to avoid deadlocks. Unlocked iteration can restart, so callers must handle repeated fences. Fence usage classes define synchronization visibility and must be chosen correctly.

## Test/Build Signals
Signals include reservation selftests, multi-object ww_mutex locking, fence add/replace behavior, RCU unlocked iteration restarts, deadline propagation, and signaled-state checks.
