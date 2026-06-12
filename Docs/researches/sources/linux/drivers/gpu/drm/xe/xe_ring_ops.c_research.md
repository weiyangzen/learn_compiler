# Research: sources/linux/drivers/gpu/drm/xe/xe_ring_ops.c

## Purpose
Implements Gen12-style ring command emission for scheduler jobs across GSC, copy, video, render, compute, and migration queues.

## Important APIs/Data Structures
- `xe_ring_ops_get()` selects `struct xe_ring_ops` by engine class and AuxCCS capability.
- `emit_job_gen12_*()` functions write scheduler jobs to LRC rings.
- Helpers emit MI commands, pipe controls, TLB/cache invalidation, aux table invalidation, user interrupts, timestamps, fake watchdog reset triggers, and batch buffer starts.
- `MAX_JOB_SIZE_DW` from `xe_ring_ops_types.h` bounds emitted command buffers.

## Control Flow
For each job, the selected ring op records the current LRC tail, optionally emits a forced-reset watchdog, copies timestamps, emits required TLB/cache/AuxCCS invalidations, stores the start seqno, starts the user batch, disables arbitration around fence signaling, writes user fences if present, stores completion seqno, and emits a user interrupt. Migration jobs emit two batch starts separated by flush/invalidate commands.

## Dependencies
Depends on GPU/MI instruction definitions, engine and GT registers, exec queues, LRC helpers, scheduler jobs, VM flags, SR-IOV mode checks, generated workaround flags, and platform feature checks.

## Integration Points
Scheduler backend calls `ring_ops->emit_job()` to materialize a `xe_sched_job` onto hardware rings. PXP submit and other kernel queues ultimately rely on these ring ops through scheduler jobs.

## Risks
Command ordering is hardware-sensitive. Incorrect cache/TLB invalidation flags can cause memory corruption or stale translations. `MAX_JOB_SIZE_DW` must cover worst-case emission. SR-IOV VF timestamp handling includes an extra store to avoid TDR arithmetic wraparound.

## Test/Build Signals
Build validates command constants and engine class selection. Runtime signals include successful job execution on every engine class, migration bind jobs, user fence writes, TLB flush behavior, and AuxCCS platforms.
