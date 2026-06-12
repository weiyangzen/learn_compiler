# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_fence.c

## Purpose
`nouveau_fence.c` implements common Nouveau fence lifecycle, wait, signal, uevent, and BO synchronization logic over Linux `dma_fence`.

## Important APIs/Data Structures
Important entry points are `nouveau_fence_context_new/del/kill/free()`, `nouveau_fence_create()`, `nouveau_fence_emit()`, `nouveau_fence_new()`, `nouveau_fence_done()`, `nouveau_fence_wait()`, `nouveau_fence_sync()`, and `nouveau_fence_unref()`. It defines legacy and uevent `dma_fence_ops`.

## Control Flow
Fence emission initializes the `dma_fence`, increments the channel sequence, calls the backend emit callback, updates already-complete fences, and appends the fence to the pending list. Updates read the backend sequence and signal all pending fences up to that seqno. Legacy waits poll with increasing sleep, while uevent signaling enables NVIF non-stall interrupts and schedules work to update fences. Context kill marks unsignaled fences with an error and signals them before channel destruction.

## Dependencies
The implementation depends on DMA reservations/fences, NVIF channel events, high-resolution timers, RCU, Nouveau DMA/channel backends, and backend fence callbacks installed by generation-specific files.

## Integration Points
`nouveau_fence_sync()` is used during GEM validation to either hardware-sync local fences via backend `sync()` or CPU-wait on foreign fences. EXEC and legacy pushbuf paths create and emit fences after submitting work.

## Risks
Fence/channel lifetime is delicate: external devices may call fence ops after a channel is gone, so RCU and context refcounts are critical. `enable_signaling` depends on uevents; fallback still eventually signals but may not callback immediately.

## Test/Build Signals
Runtime signals include BO reservation waits completing, syncobj callbacks firing, timeout paths returning `-EBUSY`, and no warnings from dead context timeline-name/signaled paths during channel teardown.
