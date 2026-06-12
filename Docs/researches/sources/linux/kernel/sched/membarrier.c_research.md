# Research: sources/linux/kernel/sched/membarrier.c

## Purpose

This file implements the `membarrier` system call. It provides process-wide or system-wide memory ordering by issuing barriers and, for expedited commands, IPIs to CPUs running relevant tasks. It also registers per-mm membarrier capabilities and keeps runqueue state synchronized with each task's `mm_struct`.

## Important APIs/Data Structures

- `MEMBARRIER_CMD_BITMASK` describes supported commands after config-dependent sync-core and rseq bits are included.
- `membarrier_ipi_mutex` serializes expedited IPI sequences.
- `ipi_mb()`, `ipi_sync_core()`, `ipi_rseq()`, and `ipi_sync_rq_state()` are remote IPI callbacks.
- `membarrier_exec_mmap()` clears membarrier registration state across exec.
- `membarrier_update_current_mm()` mirrors the next mm's membarrier state into the current runqueue.
- `membarrier_global_expedited()` targets all online CPUs running userspace tasks with global expedited registration.
- `membarrier_private_expedited()` targets CPUs running the caller's `mm`, optionally with sync-core or rseq behavior.
- `sync_runqueues_membarrier_state()` updates runqueue membarrier state after registration.
- `SYSCALL_DEFINE3(membarrier, ...)` dispatches query, registration, global, private, sync-core, rseq, and registration-query commands.

## Control Flow

The syscall first validates command-specific flags and normalizes `cpu_id` to `-1` unless CPU-specific rseq targeting is requested. Query returns the supported command mask, excluding global membarrier when nohz_full is active. Non-expedited global membarrier synchronizes RCU unless single-CPU. Registration commands set bits in `mm->membarrier_state`, synchronize matching runqueues, then set the corresponding READY bit.

Expedited global membarrier starts with `smp_mb()`, builds a cpumask of online CPUs whose runqueue state advertises global expedited support and whose current task has an mm, sends `ipi_mb`, then ends with `smp_mb()`. Private expedited commands validate registration readiness, choose the IPI callback, optionally prepare sync-core state, build a cpumask of CPUs currently running the caller's mm or validate a single target CPU, send IPIs, and finish with a caller-side barrier.

Runqueue synchronization handles the single-mm-user case locally. For shared mm users, it waits for an RCU grace period, finds online CPUs whose current task uses the mm, and sends `ipi_sync_rq_state()` so those runqueues observe the new state with a barrier.

## Dependencies

The file includes `uapi/linux/membarrier.h` and `sched.h`. It depends on scheduler runqueues, task `mm` state, RCU, CPU hotplug read locking, cpumask allocation, SMP call APIs, memory barriers, architecture sync-core support, rseq support, nohz_full state, and atomic mm registration state.

## Integration Points

Scheduler context switch code must update `rq->membarrier_state` via `membarrier_update_current_mm()`. Exec calls `membarrier_exec_mmap()` to clear stale registration. RSEQ and architecture sync-core code are integrated through dedicated IPI callbacks. Userspace observes the API through the `membarrier` syscall and command masks from `MEMBARRIER_CMD_QUERY`.

## Risks

This file is ordering-sensitive. The leading and trailing `smp_mb()` calls pair with scheduler barriers around `rq->curr` and with exit-mm/kthread-mm transitions described in the header comments. Missing an RCU or CPU hotplug guard can target freed or offline state. Registration must update both `mm->membarrier_state` and currently running runqueues before READY bits are exposed. CPU-specific rseq targeting must reject offline or mismatched-mm CPUs without reporting spurious success beyond the defined no-op path.

## Test/Build Signals

Build signals include `CONFIG_ARCH_HAS_MEMBARRIER_SYNC_CORE`, `CONFIG_RSEQ`, and nohz_full combinations. Runtime tests should exercise all syscall commands, registration-before-use permission failures, CPU-specific rseq targeting, single-thread and multi-thread mm cases, exec clearing, nohz_full rejection of global membarrier, and memory-ordering litmus tests that depend on expedited IPI barriers.
