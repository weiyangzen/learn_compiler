# Research: sources/linux/drivers/gpu/drm/msm/adreno/a8xx_gpu.c

## Purpose
`a8xx_gpu.c` implements A8xx-specific GPU bring-up, register aperture handling, ring flush behavior, hardware initialization, recovery, IRQ handling, SMMU fault reporting, LLC activation, bus quiescing, timestamp/busy accounting, and slice discovery while reusing the A6xx GMU/GPU base structures.

## Important APIs/data structures
- Public entry points include `a8xx_gpu_get_slice_info()`, `a8xx_flush()`, `a8xx_hw_init()`, `a8xx_recover()`, `a8xx_fault_handler()`, `a8xx_irq()`, `a8xx_llc_activate()`, `a8xx_bus_clear_pending_transactions()`, `a8xx_gmu_get_timestamp()`, `a8xx_gpu_busy()`, and `a8xx_progress()`.
- `struct a6xx_gpu` stores A8xx state such as cached aperture, aperture lock, slice mask, GMU state, pwrup reglist BO, SQE/AQE firmware IOVAs, current ring, and hang flag.
- `struct adreno_gpu` supplies catalog information, UBWC config, chip ID/name, UCHE trap base, and family checks.
- Register-list catalog structs (`adreno_reglist_pipe`, `adreno_reglist_list`, `adreno_reglist_pipe_list`) feed non-context programming and dynamic power-up reglist patching.
- Local interrupt masks define which RBBM/CP/global/pipe fault bits are enabled during hardware init.

## Control flow
- Aperture helpers serialize writes to `REG_A8XX_CP_APERTURE_CNTL_HOST`, cache the last pipe/slice selection, and wrap all pipe-specific register reads/writes.
- `a8xx_gpu_get_slice_info()` derives the active slice mask from catalog data and hardware fuses, updates `chip_id` slice bits, and refreshes the visible GPU name for Gen2-style partial-slice configurations.
- `a8xx_hw_init()` holds the GMU mutex and calls `hw_init()`, which requests GMU OOB ownership, clears halt/security state, programs GMEM/UCHE/UBWC/perf counters/non-context registers, configures fault masks and CP protection, initializes Adreno common state, programs SQE/AQE and ringbuffer registers, starts CP, handles secure-mode exit, patches power-up reglists, enables HWCG, yields for preemption startup, clears OOB, and optionally reacquires perf-counter OOB.
- `a8xx_flush()` updates the software ring cursor and either writes WPTR immediately when the ring is current and no preemption is active, or marks `restore_wptr` for the preemption completion path.
- IRQ handling clears RBBM status, optionally filters error interrupts, routes hang detect, CP hardware faults, bus/fuse/UCHE faults, cache-flush retirement plus preemption, and CP software preemption completion.
- Recovery halts SQE, forces runtime-power collapse through generic power domains, preserves active submit accounting, resumes power, reinitializes hardware, and clears the hung flag.

## Dependencies
- Includes MSM GEM/MMU/trace headers, `a6xx_gpu.h`, generated GMU registers, Linux bitfield/devfreq/firmware SCM/power-domain headers, and LLCC support.
- Uses A6xx/Adreno common helpers including `adreno_idle()`, `adreno_hw_init()`, `a6xx_gmu_set_oob()`, `a6xx_gmu_clear_oob()`, `a6xx_zap_shader_init()`, `a8xx_preempt_hw_init()`, `a8xx_preempt_trigger()`, and `a8xx_preempt_irq()`.
- Relies heavily on generated A8xx register macros and catalog-provided protection/non-context/power-up lists.
- Uses runtime PM, generic PM domains, DRM scheduler submission state, kthread recovery work, and LLCC slice APIs.

## Integration points
- This file is the A8xx implementation behind `msm_gpu_funcs`/Adreno catalog entries, supplying hardware-specific callbacks to the common DRM MSM GPU layer.
- It integrates with the GMU for OOB votes, always-on counters, clock gating, power counters, and recovery power-collapse coordination.
- It integrates with preemption through A8xx preemption init/trigger/IRQ paths and shared ringbuffer `restore_wptr` state.
- Fault reporting extends the common Adreno fault handler with A8xx block names and CP scratch registers.
- Snapshot/devcoredump usefulness is improved by fault-detect IRQ dumps of BR/BV pipe status and indirect buffer pointers.

## Risks
- Hardware initialization order is strict; moving security, CP init, zap shader, GMEM protect, or OOB steps can leave protected registers inaccessible or the CP wedged.
- Aperture selection is shared global state; missing acquire/release or stale cached aperture values can read/write the wrong pipe or slice.
- Recovery manipulates runtime PM and active submit counts; mismatches can leak or underflow power references.
- Interrupt filtering via `disable_err_irq` can suppress recovery-triggering errors and must remain limited to intended diagnostics.
- `a8xx_progress()` always returns true, so hang detection relies on other paths rather than per-ring progress accounting.

## Test/build signals
- Build coverage should catch generated register drift, missing catalog fields, and mismatched A8xx preemption prototypes.
- Boot on A8xx hardware should complete GMU OOB setup, CP init, secure-mode exit, and HWCG without timeout or protection faults.
- Runtime signals include successful submissions, cache-flush retire interrupts, preemption under multi-ring load, accurate busy counter samples at 19.2 MHz, SMMU fault logs with A8xx block names, and successful recovery from induced hangs.
