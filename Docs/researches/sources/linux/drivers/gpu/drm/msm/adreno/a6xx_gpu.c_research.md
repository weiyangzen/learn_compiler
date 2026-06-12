# Research: sources/linux/drivers/gpu/drm/msm/adreno/a6xx_gpu.c

## Purpose

This file is the main A6xx/A7xx/A8xx Adreno GPU implementation. It wires the DRM/MSM GPU function tables, command submission, ringbuffer flush, CP and SQE initialization, protected register setup, UBWC and cache configuration, IRQ handling, MMU fault reporting, runtime PM, recovery, LLCC setup, preemption integration, microcode loading, VM creation, and device initialization.

## Important APIs/Data Structures

- `a6xx_gpu_init()` allocates `struct a6xx_gpu`, initializes the shared Adreno GPU core, detects GMU wrapper/full GMU, sets speedbin/OPP support, installs the MMU fault handler, computes UBWC config, and initializes preemption.
- `hw_init()` is the generation-aware hardware programming sequence; `a6xx_hw_init()` wraps it with `gmu->lock`.
- `a6xx_submit()` and `a7xx_submit()` emit ringbuffer command streams for A6xx and A7xx/A8xx-style BR/BV pipelines.
- `a6xx_flush()` updates WHERE_AM_I/shadow RPTR state and writes CP_RB_WPTR through `a6xx_fenced_write()` when safe.
- `a6xx_irq()` dispatches GPU interrupts, including hang detection, CP hardware errors, timestamp retirement, preemption IRQs, UCHE faults, and A7xx fuse violations.
- Function tables `a6xx_gpu_funcs`, `a6xx_gmuwrapper_funcs`, `a7xx_gpu_funcs`, and `a8xx_gpu_funcs` are the exported integration surface for the Adreno device table.

## Control Flow

- Probe begins in `a6xx_gpu_init()`: allocate state, parse the `qcom,gmu` phandle, detect wrapper mode, initialize LLCC slices, set supported hardware from speedbin/softfuse, choose ring count based on preemption, call `adreno_gpu_init()`, initialize full GMU or wrapper GMU, install MMU fault handling, calculate UBWC config, and call `a6xx_preempt_init()`.
- Firmware loading is handled by `a6xx_ucode_load()`: create SQE and optional AQE BOs, enforce minimum SQE versions for older GPUs, set `has_whereami` where supported, allocate RPTR shadow memory when APRIV/WHERE_AM_I requires it, and allocate the A7xx power-up register-list BO.
- Hardware init takes a GMU OOB GPU vote, clears bus halts, disables secure trusted memory, programs address modes, clock gating, GBIF/VBIF QoS, UCHE trap/GMEM/cache settings, ROQ and mempool thresholds, performance counters, UBWC registers, hang detection, CP protection, generation workarounds, APRIV, interrupts, SQE base/ring base/shadow RPTRs, preemption records, CP_ME_INIT, zap shader secure-mode exit, A7xx preemption start, and finally releases the GMU OOB vote.
- Submission first switches page tables through `a6xx_set_pagetable()`, records start/end counters, emits indirect buffers, writes a sequence fence, emits cache/timestamp events, traces the submit, and flushes the ring. A7xx additionally coordinates BR/BV thread control, IFPC markers, BV fence synchronization, preemption pseudo registers, and preemption trigger.
- PM has two tracks: full GMU devices use `a6xx_gmu_pm_resume()`/`a6xx_gmu_pm_suspend()` and delegate power sequencing to `a6xx_gmu.c`; wrapper devices use `a6xx_pm_resume()`/`a6xx_pm_suspend()` to directly manage GPU/GMU clocks, OPP votes, GX/CX domains, and bus halt.
- Recovery dumps useful information, marks the GPU hung, drains active-submit PM references, forces wrapper/RGMU bus/reset where needed, forces CX domain collapse through genpd notification, restores PM usage, reinitializes hardware, and clears the hung flag.

## Dependencies

- Local MSM/Adreno infrastructure: `msm_gem`, `msm_mmu`, `msm_gpu_trace`, `adreno_gpu`, GMU helpers, preemption helpers, and GPU-state hooks behind `CONFIG_DRM_MSM_GPU_STATE`.
- Register and packet definitions from `a6xx_gpu.h`, `a6xx_gmu.xml.h`, and generated XML headers included by the header.
- Linux devfreq, OPP, PM domain, platform-device, IOMMU, LLCC, bitfield, and runtime PM APIs.
- Firmware inputs for SQE, AQE, GMU, and optional zap shader secure-mode transition.

## Integration Points

- The `adreno_gpu_funcs` instances are selected by the Adreno device table and drive the MSM GPU core callbacks for init, PM, submit, IRQ, recovery, VM creation, busy accounting, freq get/set, and crash-state get/put/show.
- `a6xx_gmu.c` supplies GMU resume/stop, frequency, OOB, SPTPRAC, and power-domain behavior used throughout hardware init and PM.
- `a6xx_preempt.c` owns preemption state and record allocation while this file emits pseudo registers, start/yield commands, and trigger/IRQ calls.
- `a6xx_gpu_state.c` is invoked through function-table hooks for devcoredump generation.
- The SMMU fault path labels faults with CP/CCU/GMU/UCHE client blocks before delegating to `adreno_fault_handler()`.
- LLCC integration activates GPU and GPUHTW slices and programs cache SCIDs before GPU use.

## Risks

- Hardware init is packed with generation predicates. Adding a GPU without the right `adreno_is_*` cases can misprogram UBWC, GMEM, cache ways, ROQ, clock gating, APRIV, reset, or secure-mode handling.
- Fenced writes rely on GMU fence status and retry timing; failures can occur during power collapse or wedged GMU state.
- A7xx BR/BV submission ordering is delicate: page-table switches, thread control, BV fences, and timestamp waits prevent cross-pipe races.
- Recovery temporarily alters `active_submits` and runtime-PM reference counts. Mistakes can leave PM refs unbalanced or domains stuck.
- SQE firmware version gating is security-sensitive for older A6xx; accepting unknown or stale firmware can break WHERE_AM_I or security fixes.
- Wrapper and full-GMU PM paths differ substantially, so fixes in one path may not cover the other.

## Test/Build Signals

- Build signal: all four function tables must type-check against `struct adreno_gpu_funcs`, including optional GPU-state hooks.
- Probe signal: `a6xx_gpu_init()` should complete with valid GMU phandle, speedbin/OPP handling, firmware BO allocation, UBWC config, VM creation, and preemption setup.
- Runtime signal: submit retirement should advance fences through `CP_CACHE_FLUSH_TS` or A7xx BR/BV timestamp flow; `msm_gpu_retire()` should run from IRQ.
- PM signal: repeated suspend/resume should not report GMU OOB, fence, slumber, LLCC, or domain-collapse errors.
- Fault/recovery signal: hang-detect IRQs, CP protected-mode errors, UCHE faults, and SMMU faults should produce labelled diagnostics and recover through `msm_gpu_hw_init()`.
