# Research: sources/linux/drivers/gpu/host1x/fence.h

## Purpose
Declares the host1x syncpoint fence object and fence-list container used by syncpoints and interrupt handling.

## Important APIs/data structures
`struct host1x_syncpt_fence` embeds `struct dma_fence`, threshold state, timeout work, atomic signaling flag, and list node. `struct host1x_fence_list` wraps a spinlock and ordered list. `host1x_fence_signal()` is exported internally.

## Control flow
Each syncpoint owns a fence list; fences are added when signaling is enabled, removed on interrupt or timeout, then completed through dma_fence APIs.

## Dependencies
Requires dma_fence, delayed work, list, spinlock, and host1x syncpoint types from adjacent headers.

## Integration points
Embedded by `struct host1x_syncpt` and consumed by `intr.c`, `fence.c`, `syncpt.c`, and channel submit completion.

## Risks
The same lock is passed to dma_fence and used for list mutation, so lock context and callback behavior must remain compatible with interrupt paths.

## Test/build signals
Compile-time signal comes from fence/intr/syncpt users. Runtime signal is ordered threshold completion without list corruption.
