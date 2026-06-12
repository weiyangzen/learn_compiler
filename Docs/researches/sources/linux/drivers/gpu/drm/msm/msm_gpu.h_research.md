# Research: sources/linux/drivers/gpu/drm/msm/msm_gpu.h

## Purpose
This header defines the common MSM GPU interfaces and shared data structures used by submit, ringbuffer, devfreq, MMU, context, crash-dump, and generation-specific GPU implementations.

## Important APIs/Data Structures
Core types include `struct msm_gpu_config`, `struct msm_gpu_funcs`, `struct msm_gpu_fault_info`, `struct msm_gpu_devfreq`, `struct msm_gpu`, `struct msm_gpu_perfcntr`, `struct msm_context`, `struct msm_gpu_submitqueue`, `struct msm_gpu_state_bo`, and `struct msm_gpu_state`. It declares submitqueue, devfreq, PM, perf counter, submit/retire, init/cleanup, and Adreno registration APIs. Inline helpers include `dev_to_gpu()`, `adreno_smmu_has_prr()`, `msm_gpu_active()`, `msm_context_is_vmbind()`, `msm_gpu_convert_priority()`, register read/write helpers, crashstate ref helpers, and `check_apriv()`.

## Control Flow
This file does not execute standalone control flow, but it defines the contracts used by implementation files. `msm_gpu_funcs` is the polymorphic dispatch table for generation-specific behavior. Context and submitqueue structures define how userspace command streams are associated with DRM scheduler entities and rings.

## Dependencies
The header includes Linux Adreno SMMU, clocks, devfreq, interconnect, OPP, regulators, DRM/MSM private headers, MSM fences, GPU tracepoints, ringbuffers, and GEM definitions.

## Integration Points
Almost every MSM GPU source file includes this header. Ringbuffer scheduling, submit ioctls, devfreq, crash-state capture, VM fault handling, and display/GPU address-space setup all depend on these shared definitions.

## Risks
Because this header encodes cross-module contracts, layout or semantic changes have wide blast radius. Priority conversion assumes lower numeric userspace priorities mean higher priority and maps them to ring plus DRM scheduler priority. Register helpers trace every access and assume 32-bit register spacing. The zero-length `_vm_bind_entity` member is used for flexible allocation and must be sized correctly by creators.

## Test/Build Signals
Build signals include all users compiling against consistent struct layouts and prototypes. Runtime signals include correct queue priority mapping, `msm_gpu_active()` reflecting fence state, and crashstate refcount helpers not racing with coredump cleanup.
