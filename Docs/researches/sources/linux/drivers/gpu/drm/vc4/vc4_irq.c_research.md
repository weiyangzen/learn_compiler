# Research: sources/linux/drivers/gpu/drm/vc4/vc4_irq.c

## Purpose

This file implements interrupt management for the VC4 generation-4 V3D rendering engine. It handles binner out-of-memory events, binning-complete interrupts, render-complete interrupts, job queue transitions, fence signaling, waitqueue wakeups, overflow-memory allocation work, IRQ installation/removal, and IRQ reinitialization after GPU reset.

## Important APIs/Data Structures

- `V3D_DRIVER_IRQS` is the driver-owned interrupt mask: `V3D_INT_OUTOMEM`, `V3D_INT_FLDONE`, and `V3D_INT_FRDONE`.
- `vc4_irq()` is the registered hard IRQ handler for the V3D interrupt line.
- `vc4_overflow_mem_work()` is deferred work used when the binner runs out of overflow memory.
- Job-list helpers from elsewhere in the vc4 driver are central: `vc4_first_bin_job()`, `vc4_last_render_job()`, `vc4_first_render_job()`, `vc4_move_job_to_render()`, `vc4_submit_next_bin_job()`, `vc4_submit_next_render_job()`, and `vc4_v3d_get_bin_slot()`.
- `vc4_irq_finish_bin_job()`, `vc4_cancel_bin_job()`, and `vc4_irq_finish_render_job()` transition queued `struct vc4_exec_info` jobs through bin, render, done, and reset-related states.
- Public control functions are `vc4_irq_install()`, `vc4_irq_uninstall()`, `vc4_irq_enable()`, `vc4_irq_disable()`, and `vc4_irq_reset()`.

## Control Flow

- Installation through `vc4_irq_install()` rejects non-VC4 generations and disconnected IRQs, initializes waitqueue/work state, clears stale IRQs, requests the IRQ, and enables FLDONE/FRDONE interrupts. OUTOMEM is enabled later when binner overflow memory exists.
- `vc4_irq()` reads `V3D_INTCTL`, acknowledges the pending bits by writing them back, disables OUTOMEM and schedules overflow-memory work if needed, finishes the current bin job on FLDONE under `job_lock`, and finishes the current render job on FRDONE under `job_lock`.
- Overflow-memory work runs outside hard IRQ context. It locks `bin_bo_lock`, allocates a binner overflow slot, attaches any previous overflow allocation to the active bin job or last render job so it can be freed later, programs `V3D_BPOA`/`V3D_BPOS`, clears OUTOMEM, and re-enables OUTOMEM.
- Finishing a bin job traces completion, moves the job to the render queue, and submits the next bin job only if perfmon compatibility allows it.
- Finishing a render job increments `finished_seqno`, moves the job to `job_done_list`, handles perfmon stop/restart conditions, submits the next render or unblocks binning as appropriate, signals and drops the job fence, wakes waiters, and schedules `job_done_work`.
- Reset handling acknowledges stale IRQs, enables all driver IRQs, cancels the current bin job, and finishes the render job under `job_lock`.
- Disable masks and clears driver interrupts, synchronizes the IRQ, and cancels pending overflow work before uninstall frees the IRQ.

## Dependencies

- Linux IRQ, workqueue, mutex, spinlock, DMA fence, and platform device infrastructure.
- DRM device helpers for logging and driver naming.
- `vc4_drv.h` supplies `struct vc4_dev`, job queues, BO state, locks, waitqueues, work items, generation fields, and helper prototypes.
- `vc4_regs.h` supplies V3D register offsets and interrupt bitfields.
- `vc4_trace.h` supplies tracepoints for bin/render completion.

## Integration Points

- GEM submit and scheduler paths enqueue bin/render jobs consumed by this file and wait on fences or `job_wait_queue`.
- V3D BO management supplies `vc4->bin_bo`, `bin_alloc_*` state, and binner slot allocation.
- Perfmon code is coordinated so bin/render jobs sharing or not sharing a perfmon do not overlap incorrectly.
- Job cleanup work (`vc4->job_done_work`) consumes `job_done_list` entries after the IRQ path moves completed jobs there.
- GPU reset code calls `vc4_irq_reset()` to restore interrupt state and reconcile active queues.

## Risks

- This file is only valid for `VC4_GEN_4`; functions warn or reject newer generations. Calling it for VC5/VC6 is a bug.
- IRQ/job list ordering relies on `job_lock`. Overflow-memory work also combines `bin_bo_lock` with `job_lock`, so lock ordering must remain consistent.
- OUTOMEM stays asserted until the underlying condition is handled; failing to disable it before scheduling work could produce an interrupt storm.
- Perfmon compatibility gates when the next bin or render job can start. Incorrect logic can corrupt counters or stall the queues.
- Fence signaling occurs under the job lock via `dma_fence_signal_locked()`. Any change must preserve fence lifetime and lock expectations.
- Reset-time queue manipulation is subtle: the current bin job is moved back to the bin list, while the current render job is completed through the normal finish path.

## Test/Build Signals

- Build signal: V3D register macros, job helper functions, tracepoints, and vc4 device fields must link.
- Install signal: `vc4_irq_install()` should succeed with a connected IRQ and reject `IRQ_NOTCONNECTED` with `-ENOTCONN`.
- Runtime signal: bin flush done advances jobs from bin to render, render done advances jobs to done, fences signal, waiters wake, and `job_done_work` runs.
- OUTOMEM signal: binner overflow events should allocate a slot, program `V3D_BPOA`/`V3D_BPOS`, clear OUTOMEM, and re-enable the interrupt without repeated errors.
- Disable/uninstall signal: no IRQ handler or overflow work should remain active after `vc4_irq_disable()` and `vc4_irq_uninstall()`.
