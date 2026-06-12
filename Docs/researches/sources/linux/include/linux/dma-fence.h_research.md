# Research: sources/linux/include/linux/dma-fence.h

## Purpose
This header defines `dma_fence`, the kernel synchronization primitive used to represent asynchronous DMA completion across drivers and subsystems.

## Important APIs/Data Structures
`struct dma_fence` contains lock state, ops, callback list or timestamp/RCU storage, context, sequence number, flags, refcount, and error status. `struct dma_fence_ops` provides driver name, timeline name, optional signaling, status, wait, release, and deadline behavior. APIs cover initialization, get/put, RCU-safe reference acquisition, signaling, callbacks, waits, status/error handling, timestamp access, deadline hints, context allocation, and container identification.

## Control Flow
A producer initializes a fence with ops, context, and sequence number, returns references to consumers, and signals it when DMA work completes or fails. Consumers add callbacks or wait; signaling records timestamp/status and invokes callbacks while releasing references through normal kref rules.

## Dependencies
The header depends on spinlocks, wait queues, lists, bit operations, krefs, RCU, scheduler wait behavior, and timekeeping.

## Integration Points
It is the synchronization substrate for dma-buf, dma-resv, GPU schedulers, display, media, and DMA engines that need cross-driver completion tracking.

## Risks
Locking and lifetime rules are strict: callbacks must hold references as required, `enable_signaling()` must handle races with immediate signal, and errors must be set before signaling. Waiting in signaling paths can deadlock.

## Test/Build Signals
Signals include fence selftests, callback add/remove races, RCU get behavior, wait interruption, error propagation, deadline callbacks, timestamp correctness, and array/chain container recognition.
