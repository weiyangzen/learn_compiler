# Research: sources/linux/drivers/gpu/drm/xe/xe_hw_fence.c

## Purpose
`xe_hw_fence.c` implements Xe hardware-backed DMA fences. A hardware fence is signaled when a GPU-written seqno in memory reaches the DMA fence sequence number, with engine IRQs scheduling irq_work to scan and signal pending fences.

## Important APIs/Data Structures
- Public APIs include module slab init/exit, IRQ init/finish/run, fence context init/finish, fence allocation/free, and fence initialization.
- `xe_hw_fence_slab` is a kmem cache for `struct xe_hw_fence`.
- `struct xe_hw_fence_irq` owns a spinlock, irq_work item, pending fence list, and enabled flag.
- `struct xe_hw_fence_ctx` stores GT, IRQ backend, DMA fence context, next seqno, and name.
- `struct xe_hw_fence` embeds `struct dma_fence`, device pointer, name, seqno IOSYS map, and pending-list link.
- `xe_hw_fence_ops` implements DMA fence driver/timeline names, signaling enablement, signaled test, and release.

## Control Flow
- Module init creates the slab cache; exit waits for RCU callbacks and destroys it.
- IRQ init initializes lock/work/list and enables signaling.
- A context gets a unique DMA fence context and starts seqnos at `XE_FENCE_INITIAL_SEQNO`.
- Allocation returns an uninitialized DMA fence from the slab; initialization fills Xe-specific fields, initializes the pending link, and calls `dma_fence_init` with the IRQ lock and next seqno.
- Enabling signaling takes an extra fence reference, links the fence on the IRQ pending list, and kicks irq_work immediately if the seqno is already complete.
- Engine IRQ calls `xe_hw_fence_irq_run`, which queues irq_work. The worker enters DMA fence signaling context, scans pending fences under lock, checks signaled state, removes completed fences, and drops the pending-list reference.
- Finish warns if pending fences remain, force-checks/signals them under lock, drops references, and synchronizes RCU before lock release is considered safe.

## Dependencies
- Depends on Linux DMA fence, irq_work, slab, RCU, spinlock, and device APIs.
- Uses Xe device/GT types, hardware engine IRQ integration, IOSYS map reads, tracepoints, and warning macros.

## Integration Points
- Hardware engine IRQ handling calls `xe_hw_fence_irq_run` for user interrupts.
- Scheduler/job completion paths allocate and initialize hardware fences with a seqno map written by GPU commands.
- DMA fence users wait on the embedded fence through standard kernel synchronization APIs.

## Risks
- The signaled test reads a GPU-updated memory location; the seqno map must remain valid until fence release.
- Pending-list membership is protected by the DMA fence external lock; misuse can double-link or leak references.
- `XE_FENCE_INITIAL_SEQNO` intentionally starts near wrap to catch wrap bugs, so comparisons must remain wrap-safe.
- Finish-time pending fences indicate shutdown ordering problems and are forcibly checked/signaled.
- Release uses RCU because DMA fence internals may outlive final put briefly.

## Test/Build Signals
- Build coverage requires DMA fence and irq_work support.
- Runtime signals include hardware seqno write causing fence completion, IRQ-driven pending list drain, immediate signaling for already-complete fences, clean module exit, and no pending-list warnings during teardown.
