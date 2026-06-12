# Research: sources/linux/drivers/gpu/drm/i915/i915_sw_fence_work.h

## Purpose
`i915_sw_fence_work.h` declares a small framework for representing asynchronous work as a DMA fence gated by i915 software-fence dependencies.

## Important APIs/data structures
`struct dma_fence_work_ops` provides a name, required `work()` callback, and optional `release()` callback. `struct dma_fence_work` embeds a `dma_fence`, spinlock, software-fence chain, preallocated DMA-fence callback, work item, and ops pointer. APIs are `dma_fence_work_init()`, `dma_fence_work_chain()`, `dma_fence_work_commit()`, and `dma_fence_work_commit_imm()`. `DMA_FENCE_WORK_IMM` is a user flag bit selecting local execution when possible.

## Control flow
Users initialize the object, optionally chain prerequisite DMA fences, then commit. Normal commit completes the software fence and allows queued work execution. Immediate commit sets a flag when there are no outstanding asynchronous waits beyond the initial reference, so the completion path can execute locally.

## Dependencies
It includes Linux DMA fence, spinlock, and workqueue headers plus `i915_sw_fence.h`.

## Integration points
This header is suitable for i915 helpers that need to publish completion as a DMA fence while running actual work only after prerequisite fences complete.

## Risks
`dma_fence_work_commit_imm()` requires the fence not be published before commit and no concurrent mutation of the software-fence pending count, or work may execute in an unexpected context.

## Test/build signals
Build checks ops and embedded callback layout. Runtime validation is through dependency completion, workqueue execution, DMA fence signaling, and reference release behavior.
