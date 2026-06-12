# Research: sources/linux/drivers/gpu/drm/msm/msm_gpu.c

## Purpose
This file provides the common MSM GPU core: power sequencing, hardware initialization, submit dispatch, retirement, hangcheck and recovery, crash-state capture, performance counter sampling, ringbuffer creation, and cleanup.

## Important APIs/Data Structures
Primary entry points are `msm_gpu_pm_resume()`, `msm_gpu_pm_suspend()`, `msm_gpu_hw_init()`, `msm_gpu_submit()`, `msm_gpu_retire()`, `msm_gpu_perfcntr_start()`, `msm_gpu_perfcntr_stop()`, `msm_gpu_perfcntr_sample()`, `msm_gpu_fault_crashstate_capture()`, `msm_gpu_create_private_vm()`, `msm_gpu_init()`, and `msm_gpu_cleanup()`. The implementation operates on `struct msm_gpu`, ringbuffers, `struct msm_gem_submit`, and `struct msm_gpu_state`.

## Control Flow
Initialization maps MMIO, requests IRQ, discovers clocks/regulators, initializes devfreq, creates a GPU VM, allocates shared memptrs, and creates ringbuffers. Submit dispatch powers the device, initializes hardware if needed, records the submit on the ring in-flight list, updates active/devfreq state, calls the generation-specific submit hook, and starts hangcheck. IRQ or timer retirement updates fences, queues retire work, and frees completed submits. Hang recovery finds the offending submit, records fault counts and RD/crash dumps, advances fences, recovers hardware, and replays remaining submits.

## Dependencies
It depends on platform IRQ/resources, clocks, regulators, runtime PM, DRM scheduler/fences, devcoredump, MSM GEM, MSM MMU/VM, MSM ringbuffers, MSM devfreq, and generation-specific `msm_gpu_funcs`.

## Integration Points
Adreno-specific drivers provide `msm_gpu_funcs` hooks. `msm_ringbuffer.c` invokes `msm_gpu_submit()` from scheduler jobs. `msm_gem_submit.c` and VM_BIND paths provide submit objects and VMs. `msm_rd.c` and devcoredump consume crash-state snapshots.

## Risks
Recovery and retirement depend on precise fence ordering and locking between `gpu->lock`, ring `submit_lock`, runtime PM, and scheduler callbacks. User-managed VM faults mark VMs unusable and can no-op replayed submits. The local source snapshot contains a duplicated `} else {` in `recover_worker()` near unknown-task logging, which is a direct compile-risk signal if this file is built as shown.

## Test/Build Signals
Build should catch syntax and hook signature problems. Runtime signals include successful PM resume/suspend, ring submit/retire tracepoints, hangcheck recovery logs, devcoredump creation, fdinfo engine counters, and no leaks during GPU cleanup after failed init.
