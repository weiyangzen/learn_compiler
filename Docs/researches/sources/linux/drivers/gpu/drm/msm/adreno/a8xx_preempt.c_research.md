# Research: sources/linux/drivers/gpu/drm/msm/adreno/a8xx_preempt.c

## Purpose
`a8xx_preempt.c` implements A8xx ringbuffer preemption using the shared A6xx preemption state helpers and A8xx-specific context-switch registers. It mirrors the A6xx flow while adapting postamble registers, keepalive voting, and context-switch register addresses for A8xx hardware.

## Important APIs/data structures
- Public entry points are `a8xx_preempt_hw_init()`, `a8xx_preempt_trigger()`, and `a8xx_preempt_irq()`.
- Shared helpers from `a6xx_preempt.h` handle `preempt_state`, WPTR restoration, and next-ring selection.
- `struct a6xx_gpu` stores current/next ring, per-ring preempt record pointers/IOVAs, SMMU info pointers/IOVAs, policy flags, postamble state, timer, and evaluation lock.
- `struct a6xx_preempt_record` and `struct a7xx_cp_smmu_info` remain the GPU-visible restore and SMMU metadata formats.

## Control flow
- `a8xx_preempt_hw_init()` initializes each ring's preempt record, zeros A8xx context-switch SMMU info, enables GMEM save/restore, resets preempt state, initializes `eval_lock`, and selects ring 0.
- `a8xx_preempt_trigger()` serializes ring evaluation, atomically starts the state machine, builds `A8XX_CP_CONTEXT_SWITCH_CNTL`, picks the next ring, updates current WPTR when no switch is needed, or programs target ring SMMU/preempt state before writing A8xx restore-address and control registers.
- The trigger path votes A8xx preemption keepalive, arms the same 10-second watchdog timer allocated by the A6xx init path, toggles A8xx perf-counter SRAM postamble depending on sysprof state, sets `PREEMPT_TRIGGERED`, and starts the hardware switch.
- `a8xx_preempt_irq()` accepts the completion only from `PREEMPT_TRIGGERED`, deletes the watchdog, checks that `A8XX_CP_CONTEXT_SWITCH_CNTL_STOP` cleared, installs `next_ring`, restores WPTR, drops keepalive, traces completion, and retriggers preemption to catch skipped requests.

## Dependencies
- Includes MSM GEM/MMU/trace headers, `a6xx_gpu.h`, generated GMU registers, and `a6xx_preempt.h`.
- Depends on A8xx generated register constants for context-switch control, SMMU info, restore address, keepalive, and perf-counter SRAM init/status.
- Reuses `a6xx_fenced_write()` for ordered register writes and `get_next_ring()`/`update_wptr()` for shared ring policy.
- Requires `a6xx_preempt_init()`-style allocation of preempt records, SMMU info buffers, postamble buffer, and timer before these hardware paths execute.

## Integration points
- Called from `a8xx_gpu.c` during hardware initialization and IRQ dispatch.
- Cooperates with `a8xx_flush()`, which marks `ring->restore_wptr` when submissions target a non-current ring or preemption is in flight.
- Uses the common recovery worker on completion faults and the shared tracepoints for visibility.
- Shares `struct a6xx_gpu` with the A8xx GPU implementation rather than defining a separate A8xx preemption state object.

## Risks
- The file assumes the A6xx allocation/fini path is suitable for A8xx records and postamble memory; divergence in A8xx record requirements would need matching allocation changes.
- Mixed A6xx/A8xx register names make accidental use of the wrong register family a high-risk edit.
- No local watchdog callback is defined here; the timer behavior depends on setup in the shared A6xx preemption initialization path.
- As with A6xx, races around `preempt_state`, `ring->preempt_lock`, and `restore_wptr` can drop submissions or write stale WPTR values.

## Test/build signals
- Build should catch missing A8xx context-switch and keepalive register definitions.
- Multi-ring A8xx runtime testing should show `trace_msm_gpu_preemption_trigger` and `trace_msm_gpu_preemption_irq` pairs, no preemption timeout logs, and correct ring progress after cache-flush retire interrupts.
- Sysprof/perfcounter sessions exercise the postamble enable/disable path.
