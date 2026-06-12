# Research: sources/linux/drivers/gpu/drm/msm/adreno/a6xx_preempt.c

## Purpose
`a6xx_preempt.c` implements ringbuffer preemption for A6xx-family GPUs with multiple rings. It allocates per-ring preemption records and SMMU context buffers, initializes hardware state, triggers context switches between ringbuffers, handles preemption completion interrupts, and disables preemption when initialization fails.

## Important APIs/data structures
- Public entry points are `a6xx_preempt_init()`, `a6xx_preempt_fini()`, `a6xx_preempt_hw_init()`, `a6xx_preempt_trigger()`, and `a6xx_preempt_irq()`.
- `struct a6xx_gpu` carries `preempt_state`, `preempt[]`, `preempt_iova[]`, `preempt_bo[]`, `preempt_smmu[]`, `preempt_smmu_iova[]`, `cur_ring`, `next_ring`, `eval_lock`, `preempt_timer`, and postamble buffer state.
- `struct a6xx_preempt_record` is the GPU-visible context-switch restore record. `struct a7xx_cp_smmu_info` carries TTBR/context information for the ring being switched to.
- The shared inline helpers in `a6xx_preempt.h` provide atomic state transitions, write-pointer restoration, and highest-priority non-empty ring selection.

## Control flow
- `a6xx_preempt_init()` skips single-ring GPUs, allocates a preempt record and SMMU info buffer per ring, initializes default preemption policy fields, creates the postamble BO, and sets up a 10-second watchdog timer.
- `a6xx_preempt_hw_init()` programs per-ring record defaults after GPU reset, writes zero SMMU info to signal no active pagetable switch, enables GMEM save/restore, resets preempt state, initializes `eval_lock`, and selects ring 0 as current.
- `a6xx_preempt_trigger()` moves state from `PREEMPT_NONE` to `PREEMPT_START`, selects the next runnable ring, updates current-ring WPTR if no switch is needed, or fills the target ring's SMMU/preempt record, votes keepalive, writes context-switch restore addresses, arms the watchdog, toggles the sysprof postamble, and writes `CP_CONTEXT_SWITCH_CNTL`.
- `a6xx_preempt_irq()` accepts only `PREEMPT_TRIGGERED`, cancels the watchdog, checks that the hardware stop bit cleared, installs `next_ring` as `cur_ring`, restores WPTR, clears keepalive, traces completion, and retriggers in case a request was skipped while one was in flight.
- The watchdog callback turns a stuck `PREEMPT_TRIGGERED` state into `PREEMPT_FAULTED` and queues GPU recovery.

## Dependencies
- Includes `msm_gem.h`, `a6xx_gpu.h`, generated A6xx GMU register definitions, `a6xx_preempt.h`, `msm_mmu.h`, and trace hooks.
- Uses DRM GEM helpers to allocate GPU-visible preemption buffers and MMU helpers to seed TTBR/ASID data.
- Uses timer, spinlock, atomic, refcount, workqueue, and trace infrastructure from the kernel and DRM/MSM GPU stack.
- Depends on command packet macros (`PKT7`, `CP_REG_RMW`, `CP_WAIT_REG_MEM`, `CP_NOP`) for the preemption postamble.

## Integration points
- Called from A6xx GPU setup/teardown and interrupt handling, and from submit/retire paths that need to switch to higher-priority rings.
- Cooperates with ringbuffer submission through `ring->preempt_lock`, `ring->restore_wptr`, `get_wptr()`, `memptrs->ttbr0`, and `memptrs->context_idr`.
- Queues `gpu->recover_work` on timeout or hardware completion fault.
- Tracepoints `trace_msm_gpu_preemption_trigger()` and `trace_msm_gpu_preemption_irq()` expose preemption behavior to tracing tools.

## Risks
- Correctness depends on atomic `preempt_state` transitions and memory barriers; races can leave rings with stale WPTRs or skipped preemption requests.
- Buffer allocation failure forces `gpu->nr_rings = 1`, disabling preemption globally, but partial allocation cleanup only releases `preempt_bo[]` and relies on object state being valid.
- The 10-second timeout is a policy constant; very slow hardware or wedged GMU/GPU states may cause recovery churn.
- SMMU info currently seeds `asid` with a sentinel value and updates only TTBR/context ID at trigger time, so hardware/firmware expectations must match this record format.
- Postamble toggling depends on `sysprof_active`; an incorrect postamble state can affect perf-counter SRAM reset during context switch.

## Test/build signals
- Build coverage should catch missing register definitions, preempt record fields, command packet macros, and tracepoint prototypes.
- Runtime validation needs multiple rings; single-ring devices bypass most logic.
- Useful signals include preemption tracepoints, lack of "preemption timed out" and "Preemption failed to complete" logs, ring progress under mixed-priority submissions, and successful recovery after induced preemption faults.
