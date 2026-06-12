# Research: sources/linux/drivers/gpu/drm/i915/i915_sw_fence_work.c

## Purpose
`i915_sw_fence_work.c` adapts a software-fence dependency chain into a `dma_fence`-backed work item. It delays work execution until chained dependencies complete, then signals a DMA fence that external users can wait on.

## Important APIs/data structures
Exports are `dma_fence_work_init()` and `dma_fence_work_chain()`. Internal helpers include `fence_notify()`, `fence_work()`, `fence_complete()`, `get_driver_name()`, `get_timeline_name()`, and `fence_release()`. The primary data structure is `struct dma_fence_work` from the header.

## Control flow
Initialization sets up a DMA fence, software fence chain, spinlock, and work item. `dma_fence_work_chain()` attaches a DMA fence dependency to the software chain. When the chain completes, `fence_notify()` propagates errors; if no error exists it either runs the work immediately or queues it on `system_dfl_wq`, and work completion runs the optional release callback before signaling the DMA fence.

## Dependencies
It depends on Linux DMA fences, workqueues, spinlocks, and `i915_sw_fence`.

## Integration points
Any i915 asynchronous operation that needs a DMA-fence result after prerequisite fences can embed `struct dma_fence_work` and provide `dma_fence_work_ops`.

## Risks
The immediate execution path depends on commit-before-publication semantics documented in the header. Reference counting must balance the DMA fence get/put around queued work and chain free notifications.

## Test/build signals
Build validates DMA-fence ops shape. Runtime signals are correct DMA fence signaling, error propagation from dependencies, and absence of use-after-free in queued work release.
