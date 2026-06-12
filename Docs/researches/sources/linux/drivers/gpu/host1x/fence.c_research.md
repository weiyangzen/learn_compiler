# Research: sources/linux/drivers/gpu/host1x/fence.c

## Purpose
Implements dma_fence objects backed by host1x syncpoint thresholds.

## Important APIs/data structures
`host1x_fence_create()`, `host1x_fence_signal()`, and `host1x_fence_cancel()` manage `struct host1x_syncpt_fence` with dma_fence ops for driver/timeline naming and enable-signaling.

## Control flow
Fence creation initializes a dma_fence with the syncpoint fence-list lock. Enabling signaling checks immediate expiration, takes references for interrupt and optional timeout paths, schedules a 30-second reaper if requested, and queues the fence under interrupt management. Interrupt signaling or timeout uses an atomic flag to ensure only one path completes the fence and releases references.

## Dependencies
Depends on dma_fence, delayed work, syncpoint expiration, and `intr.c` list management.

## Integration points
Used by `syncpt.c` waits and `channel_hw.c` submit-complete callbacks that schedule CDMA cleanup after jobs finish.

## Risks
Reference balancing between interrupt and timeout paths is subtle. Incorrect cancellation can leave fences queued forever or double-put dma_fence references.

## Test/build signals
Runtime signals include timely submit-complete callbacks, `-ETIMEDOUT` on stale fences, and no fence reference leaks under timeout/cancel stress.
