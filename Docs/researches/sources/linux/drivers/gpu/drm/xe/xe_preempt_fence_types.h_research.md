# Research: sources/linux/drivers/gpu/drm/xe/xe_preempt_fence_types.h

## Purpose
`xe_preempt_fence_types.h` defines the storage layout for a Xe preempt fence.

## Important APIs/Data Structures
- `struct xe_preempt_fence` embeds `struct dma_fence` as `base`.
- `link` is used while the unarmed fence is kept on pending lists.
- `q` stores the exec queue being preempted.
- `preempt_work` runs asynchronous suspend/wait/signal logic.
- `lock` is the dma-fence spinlock.
- `error` stores an immediate preemption error to apply during signaling.

## Control Flow
No functions are implemented here. The fields are initialized and consumed by `xe_preempt_fence.c`.

## Dependencies
The header includes Linux dma-fence and workqueue headers and forward-declares `struct xe_exec_queue`.

## Integration Points
- `xe_preempt_fence.h` exposes helpers around this structure.
- VM and exec-queue scheduling code depend on the embedded list node and dma-fence base.

## Risks
- The embedded dma-fence must remain first-class lifetime state; freeing an armed object manually would break dma-fence ownership.
- `q` must hold a reference while work is pending.
- `error` is written before queued work and read in the worker, so ordering relies on workqueue scheduling and object lifetime.

## Test/Build Signals
- Build coverage catches field-name drift with the implementation.
- Runtime preemption and rebind tests validate object lifetime and work scheduling.
