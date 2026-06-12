# Research: sources/linux/drivers/gpu/drm/msm/adreno/a5xx_preempt.c

## Purpose

This file implements A5xx multi-ring preemption. It allocates per-ring preemption records, chooses the next runnable ring, coordinates lockless state transitions, triggers hardware context switches, handles preemption-complete interrupts, and starts recovery when preemption times out or fails.

## Important APIs/Data Structures

- `try_preempt_state()` and `set_preempt_state()` wrap atomic state transitions with required memory barriers.
- `get_next_ring()` chooses the highest-priority non-empty ring, accounting for the current ring's last submitted sequence number.
- `a5xx_preempt_trigger()` starts a preemption if a better ring is available, writes the restore record address, arms a watchdog timer, and writes `CP_CONTEXT_SWITCH_CNTL`.
- `a5xx_preempt_irq()` completes a triggered preemption, verifies hardware cleared context-switch control, updates `cur_ring`, writes the new WPTR, and tries to preempt again.
- `a5xx_preempt_hw_init()` initializes preemption records on hardware init and resets state.
- `preempt_init_ring()` allocates the record and counter BOs for one ring.
- `a5xx_preempt_init()` and `a5xx_preempt_fini()` manage lifetime.

## Control Flow

Initialization does nothing for one-ring GPUs. Otherwise, each ring gets a 64 KiB preemption record plus counter storage, and the preemption lock/timer are initialized. Hardware init later resets `cur_ring` to ring 0, fills record fields with ring base/RPTR address/defaults, writes zero SMMU switch info, and sets state to `PREEMPT_NONE`.

When submit or cache-flush IRQ calls `a5xx_preempt_trigger()`, the code serializes decisions with `preempt_start_lock`, transitions `NONE` to `START`, finds the next ring, aborts if no switch is needed while safely updating WPTR, or records the incoming ring WPTR, writes restore address, arms the timer, sets `TRIGGERED`, and starts hardware preemption. IRQ completion transitions `TRIGGERED` to `PENDING`, deletes the timer, validates hardware state, commits `cur_ring = next_ring`, updates WPTR, returns to `NONE`, and checks for another pending switch.

## Dependencies

The file depends on `a5xx_gpu.h`, MSM GEM helpers, ringbuffer locks and pointer helpers, timer APIs, atomics/memory barriers, GPU worker recovery infrastructure, and A5xx context-switch registers.

## Integration Points

`a5xx_gpu.c` calls preemption init/fini/hw_init/trigger/irq from probe, destroy, hardware init, submit, and interrupt paths. `a5xx_flush()` checks `a5xx_in_preempt()` to avoid racing WPTR writes. The preemption records defined in `a5xx_gpu.h` are shared with CP firmware.

## Risks

This is concurrency-sensitive code. Incorrect memory ordering can make hardware see stale record data or ring WPTRs. The watchdog timeout is long but recovery-triggering; false timeouts would reset active work. `a5xx_preempt_fini()` iterates `gpu->nr_rings`, so callers that reduce `nr_rings` after partial allocation must be careful about leaks or stale pointers. If `WHERE_AM_I` support is absent, main firmware loading disables multi-ring support; preemption code assumes it is only active when shadow RPTR records are valid.

## Test/Build Signals

Build success requires current timer and GEM APIs. Runtime validation includes preemption records named `preempt` and `preempt_counters`, successful switching among multiple rings, CP software interrupts completing preemption, no watchdog-triggered recovery under load, and correct fallback to one ring when allocation or firmware support is missing. Stress tests should submit work across priority rings while forcing retire and recovery races.
