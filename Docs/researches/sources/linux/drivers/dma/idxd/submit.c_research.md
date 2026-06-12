# Research: sources/linux/drivers/dma/idxd/submit.c

## Purpose
This file owns descriptor allocation and hardware submission for IDXD work queues. It hands out software descriptors from a bitmap-backed pool, publishes interrupt-requesting descriptors to the IRQ-side tracking lists, performs the actual `iosubmit_cmds512` or `enqcmds` submission, and aborts pending descriptors when submission fails.

## Important APIs/Data Structures
- `idxd_alloc_desc()` and `idxd_free_desc()` are exported allocation APIs for other IDXD clients.
- `idxd_submit_desc()` is the exported submission API.
- `idxd_enqcmds()` wraps the `enqcmds` instruction with a retry budget configured per shared work queue.
- `struct idxd_desc` carries the hardware descriptor, completion record, CPU ownership, queue pointer, and list/llist links.
- `struct idxd_wq` contributes the descriptor array, `sbitmap_queue`, `wq_active` `percpu_ref`, `wq_resurrect` completion, and IRQ entry.
- `struct idxd_irq_entry` provides `pending_llist` and `work_list` shared with the IRQ completion path in `irq.c`.

## Control Flow
- `idxd_alloc_desc()` first rejects disabled devices, then tries to grab a descriptor slot from the workqueue `sbitmap_queue`.
- For blocking allocation it sleeps with `sbitmap_prepare_to_wait()` until a slot appears or a signal interrupts the wait; nonblocking allocation returns `-EAGAIN` immediately.
- Allocation funnels through `__get_desc()`, which zeroes the hardware descriptor and completion record, records the CPU that owns the slot, and preloads the device PASID when PASID is enabled.
- `idxd_submit_desc()` first checks device state, then acquires a live reference on `wq_active`. If submissions are paused, it waits on `wq_resurrect` and retries, returning `-ENXIO` if the queue stays dead.
- If the descriptor requests completion interrupt (`IDXD_OP_FLAG_RCI`), it is assigned the queue interrupt handle and published to `pending_llist` before the MMIO submission barrier.
- Dedicated queues use `iosubmit_cmds512()` directly; shared queues call `idxd_enqcmds()`, which busy-retries `enqcmds()` up to `wq->enqcmds_retries`.
- On shared-queue submission failure, the function drops the live reference and aborts the published descriptor through `llist_abort_desc()`, which marks its completion status as software abort and either completes it immediately or leaves the IRQ thread to observe the abort marker.
- `idxd_free_desc()` returns the slot to the bitmap allocator using the stored CPU and descriptor ID.

## Dependencies
- Depends on `idxd.h` and `registers.h` for workqueue, descriptor, and PASID/device-state definitions.
- Uses Linux `sbitmap_queue`, completion primitives, `percpu_ref`, lockless linked lists, and regular linked lists.
- Integrates with `irq.c` for descriptor retirement: submission-side publishing into `pending_llist` is only meaningful because the IRQ thread later consumes it.
- Uses architecture-specific submission helpers `iosubmit_cmds512()` and `enqcmds()`.

## Integration Points
- Exported with `EXPORT_SYMBOL_NS_GPL(..., "IDXD")`, so other in-kernel IDXD users can allocate and submit descriptors through this file.
- The sysfs `enqcmds_retries` knob in `sysfs.c` directly influences `idxd_enqcmds()` behavior for shared queues.
- Interrupt-handle revoke recovery in `irq.c` can resubmit descriptors through `idxd_submit_desc()` after updating queue handles.
- Completion records produced by hardware are consumed later by `irq.c` and by higher-level DMA completion helpers called from the abort path.

## Risks
- The publication order of descriptor data versus hardware submission depends on the `wmb()` barrier; removing or weakening it would risk devices reading partially initialized descriptors.
- The abort path is subtle because descriptors can be concurrently moving between `pending_llist`, `work_list`, and IRQ-local temporary state. The code documents one race where the IRQ thread owns the descriptor and must observe the abort status later.
- Shared-workqueue retries are purely spin-based with `cpu_relax()`. Under persistent congestion or guest sharing, this can waste CPU while still failing eventually.
- Descriptor slots are keyed by CPU in the `sbitmap_queue`; any misuse of `desc->cpu` on free would corrupt allocator accounting.

## Test/Build Signals
- Build signals include three exported symbols used by the rest of the driver stack.
- Runtime signals include `-EAGAIN`, `-EIO`, and `-ENXIO` return codes that distinguish queue pressure, disabled device, and dead queue conditions.
- Debug logging in resubmit/abort flows happens outside this file, but submission success is observable through later IRQ completions and descriptor recycling.
