# Research: sources/linux/include/trace/events/dma_fence.h

## Purpose
This header defines the `dma_fence` trace system for synchronization fence lifecycle and wait/signal activity. It records enough identity to follow a fence through emit, init, destroy, signal enablement, signaling, and wait start/end.

## Important APIs/data structures
The single event class `dma_fence` accepts `struct dma_fence *`. It records driver name, timeline name, context, and sequence number. The defined events are `dma_fence_emit`, `dma_fence_init`, `dma_fence_destroy`, `dma_fence_enable_signal`, `dma_fence_signaled`, `dma_fence_wait_start`, and `dma_fence_wait_end`.

## Control flow
Every event uses the same `TP_fast_assign` sequence: call `fence->ops->get_driver_name(fence)` and `get_timeline_name(fence)`, then snapshot `fence->context` and `fence->seqno`. The comment at the top documents the synchronization contract: callers must use these tracepoints only when they cannot race with signaling, such as while holding `fence->lock` after checking not-signaled, or in the signaling path itself.

## Dependencies
The header includes `<linux/tracepoint.h>` and forward-declares `struct dma_fence`; field access relies on the includer already having the full dma-fence definition. It depends on the fence ops callbacks and trace string helpers.

## Integration points
DMA fence core and driver synchronization paths can emit these events under the `dma_fence` trace system. Consumers can correlate context/seqno with driver/timeline names to diagnose GPU, display, or shared-buffer synchronization stalls.

## Risks
The key risk is violating the race-safety rule documented in the header. Calling these tracepoints when the fence can be signaled or destroyed concurrently could dereference unstable ops or names. The event also depends on driver callbacks returning stable strings.

## Test/build signals
Build coverage must include dma-fence users that instantiate tracepoints after the full `struct dma_fence` definition is visible. Runtime checks can enable `dma_fence:*` while exercising fence creation, signal, wait, and destruction paths; correct output should show matching driver/timeline/context/seqno across lifecycle events.
