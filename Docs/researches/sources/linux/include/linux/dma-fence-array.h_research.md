# Research: sources/linux/include/linux/dma-fence-array.h

## Purpose
This header defines a dma-fence container that represents an array of fences and signals when its component fences satisfy the configured condition.

## Important APIs/Data Structures
`struct dma_fence_array_cb` stores per-child callback state. `struct dma_fence_array` embeds a base `struct dma_fence`, holds an array of fence pointers, callback array, count, atomic pending count, and a `signal_on_any` mode. APIs allocate, initialize, create, iterate, and match contexts.

## Control Flow
A caller creates an array fence from child fences. The container registers callbacks and updates its pending count as children signal. Iteration helpers expose contained fences for unwrapping or inspection.

## Dependencies
It depends on the base `dma-fence.h` synchronization primitive, atomic counters, and callback mechanisms.

## Integration Points
It is used when a shared buffer or command submission depends on multiple independent fences, and it is recognized by `dma_fence_is_array()` and fence unwrapping helpers.

## Risks
Child fence references and callbacks must be balanced. `signal_on_any` changes completion semantics and must match caller expectations. Context matching must account for nested containers.

## Test/Build Signals
Signals include array creation with zero, one, and many fences; all-fence and any-fence signaling; iteration correctness; and callback cleanup on early release.
