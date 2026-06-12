# Research: sources/linux/drivers/gpu/drm/msm/adreno/a5xx_gpu.c

## Purpose

This file implements the Adreno A5xx generation backend. It is substantially more complex than A2xx-A4xx because it manages firmware as GPU BOs, 64-bit command streams, optional multi-ring preemption, secure-mode/zap shader handling, GPMU power initialization, detailed fault IRQ handling, crashdump-assisted state capture, UBWC configuration, speed-bin handling, and generation-specific runtime PM.

## Important APIs/Data Structures

- `a5xx_submit()` emits CP packet7 command streams, configures preemption save records, submits IBs, writes fences, yields for context switching, flushes, and triggers preemption.
- `a5xx_flush()` updates optional `WHERE_AM_I` shadow read pointers, advances ring pointers under `preempt_lock`, and writes hardware WPTR only when the ring is current and not preempting.
- `a5xx_ucode_load()` creates GPU-addressable PM4/PFP firmware BOs and detects `WHERE_AM_I` support from PFP firmware; without it, multi-ring preemption is disabled.
- `a5xx_hw_init()` programs VBIF/RBBM/UCHE/CP protection/64-bit address mode/workarounds, initializes firmware, ringbuffer, preemption, ME, power/GPMU, secure mode, and initial yield.
- `a5xx_irq()` decodes RBBM, CP, hang, UCHE, GPMU, cache flush, and preempt-complete interrupts.
- `a5xx_gpu_state_get()` disables HWCG, collects generic state, optionally uses the CP crashdumper to read HLSQ aperture registers, and restores HWCG.
- `a5xx_gpu_funcs` exports all callbacks, including debugfs/devcoredump hooks when configured.

## Control Flow

Probe enters `a5xx_gpu_init()`: allocate `struct a5xx_gpu`, set register ranges and default leakage, apply speed-bin OPP support, choose ring count (A510 forced to one), initialize common Adreno state, publish speedbin, install an MMU fault handler, initialize preemption buffers, copy common UBWC config, and set the UCHE trap base. Firmware loading later allocates PM4/PFP BOs and optional shadow memory.

Hardware initialization configures common registers and workarounds, calls shared `adreno_hw_init()`, prepares GPMU firmware for A530/A540, writes firmware instruction base addresses, configures ringbuffer and optional shadow RPTR, initializes preemption records, enables interrupts, starts ME, initializes GPMU/power, emits an A530 stat event workaround, exits secure mode using zap shader or `SECVID_TRUST_CNTL`, and yields the initial ring.

Submission sets global/local preemption controls, programs the save preempt record, emits indirect buffers, periodically updates shadow RPTR, emits render-mode termination, writes fence/cache flush, yields for context switch, flushes without extra `WHERE_AM_I`, and tries preemption. IRQs clear safe bits first, classify errors, retire fences on cache flush, and complete preemption on CP software interrupts.

## Dependencies

The implementation depends on `a5xx_gpu.h`, `msm_gem`, `msm_mmu`, Adreno common helpers, Linux firmware SCM calls (`qcom_scm_set_remote_state`), PM OPP and NVMEM speed-bin APIs, UBWC config helpers, ringbuffer packet macros, worker/timer recovery infrastructure, and firmware/zap files selected by the catalog.

## Integration Points

`a5xx_catalog.c` supplies firmware, zap firmware, quirks, GMEM size, and revision data. `a5xx_power.c` is called through `a5xx_power_init()` and `a5xx_gpmu_ucode_init()`. `a5xx_preempt.c` owns preemption state transitions used by submit/IRQ/hw init. `a5xx_debugfs.c` is plugged through `.debugfs_init`. The MMU fault handler connects A5xx scratch/fault metadata to `adreno_fault_handler()`. Shared DRM/MSM paths call the exported `msm_gpu` callbacks.

## Risks

There are many concurrency-sensitive paths around preemption, ring pointer updates, IRQs, timers, and recovery. Multi-ring support depends on PFP firmware supporting `WHERE_AM_I`; otherwise the code mutates `gpu->nr_rings` to one. `a5xx_submit_in_rb()` reuses loop variable `i` in the inner copy loop, which is a high-risk pattern for command-list iteration if that sudo path is enabled. Secure-mode handling depends on zap shader availability and device tree accuracy. Crashdump HLSQ capture allocates memory and is skipped during IOMMU stalls; failures silently reduce debug detail. Hardware setup uses hard-coded workarounds and protection ranges that are sensitive to chip revision and quirks.

## Test/Build Signals

Build coverage requires A5xx XML registers, SCM firmware APIs, NVMEM/OPP APIs, UBWC config, and debugfs/devcoredump conditionals. Runtime validation includes PM4/PFP BO allocation, optional GPMU firmware initialization on A530/A540, successful ME init/idle, zap shader secure-mode exit, fence retirement, preemption switching across rings, clean suspend/resume, and devcoredump register capture. Fault tests should exercise CP opcode/protection errors, UCHE OOB, hang detect, SMMU faults, and preemption timeout recovery.
