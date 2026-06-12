# Research: sources/linux/drivers/gpu/drm/xe/xe_hw_fence_types.h

## Purpose
`xe_hw_fence_types.h` defines the structures used by Xe hardware-backed DMA fence signaling.

## Important APIs/Data Structures
- `struct xe_hw_fence_irq` contains the spinlock protecting fences and pending list, irq_work item, pending list head, and enabled flag.
- `MAX_FENCE_NAME_LEN` limits context/fence timeline names to 16 bytes.
- `struct xe_hw_fence_ctx` stores the GT, associated IRQ backend, DMA fence context ID, next seqno, and timeline name.
- `struct xe_hw_fence` embeds the base `dma_fence`, Xe device pointer, timeline name, seqno IOSYS map, and list link for pending IRQ signaling.

## Control Flow
- IRQ state is initialized per engine class and used as the external DMA fence lock.
- Fence contexts allocate monotonically increasing seqnos and provide naming.
- Each initialized hardware fence is linked to the pending list when signaling is enabled and removed when the seqno indicates completion.

## Dependencies
- Includes Linux DMA fence, IOSYS map, irq_work, list, and spinlock headers.
- Forward-declares `struct xe_device` and `struct xe_gt`.

## Integration Points
- Used by `xe_hw_fence.c`, hardware engine IRQ handling, and scheduler/job code that embeds or references DMA fences.
- The seqno map connects GPU completion writes to kernel DMA fence signaling.

## Risks
- The IRQ lock is shared with DMA fence initialization and pending-list operations; lock lifetime must outlive fences.
- Name length truncation is possible and expected.
- Pending list link must be initialized before signaling and empty before release.

## Test/Build Signals
- Build validation is type compatibility with DMA fence and irq_work APIs.
- Runtime validation includes correct pending-list behavior and seqno-based signaling under interrupt load.
