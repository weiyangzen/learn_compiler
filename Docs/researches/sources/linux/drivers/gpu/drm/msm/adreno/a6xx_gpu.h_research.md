# Research: sources/linux/drivers/gpu/drm/msm/adreno/a6xx_gpu.h

## Purpose

This header defines the A6xx-family GPU private state and cross-file interface. It combines Adreno base state, GMU state, firmware buffers, preemption buffers, shadow RPTR storage, LLCC state, hardware register-list metadata, preemption record formats, protected-register macros, function-table declarations, and prototypes used by GMU, GPU, preemption, A8xx, and crash-state code.

## Important APIs/Data Structures

- `struct cpu_gpu_lock` describes the GPU-visible spinlock/register-list buffer used by A7xx power-up/preemption register restoration.
- `struct a6xx_info` extends the device catalog with hardware clock-gating lists, protected-register ranges, preemption/IFPC register lists, GBIF CX config, non-context lists, GMU chip ID, BCM definitions, and tuning values.
- `struct a6xx_gpu` embeds `struct adreno_gpu base` and carries SQE/AQE BOs, current/next ring pointers, per-ring preemption records and SMMU info buffers, preemption state/timer, postamble BO, `struct a6xx_gmu`, shadow RPTR BO, power-up register-list BO, LLCC handles, aperture state, slice mask, and hung flags.
- `struct a6xx_preempt_record` and `struct a7xx_cp_smmu_info` define CPU/GPU-shared memory layouts consumed by CP firmware during context switching.
- `A6XX_PROTECT_NORDWR()` and `A6XX_PROTECT_RDONLY()` encode CP protected-register entries.
- Public function-table declarations include `a6xx_gpu_funcs`, `a6xx_gmuwrapper_funcs`, `a7xx_gpu_funcs`, and `a8xx_gpu_funcs`.

## Control Flow

- The header's inline helpers support implementation flow: `to_a6xx_gpu()` casts from Adreno base state, `a6xx_has_gbif()` chooses GBIF versus VBIF paths, LLCC helpers read/write CX cache-control registers, and `shadowptr()` computes per-ring shadow RPTR addresses.
- `enum a6xx_preempt_state` documents the lockless preemption state machine from `PREEMPT_NONE` through START, TRIGGERED, PENDING, FINISH, and FAULTED.
- `a6xx_in_preempt()` uses memory barriers around `preempt_state` reads so flush paths can decide whether to write a hardware WPTR or defer restoration.
- Prototypes declare the major lifecycle and cross-module calls: GMU resume/stop/init/remove, preemption init/trigger/IRQ/fini, GPU-state get/put/show, bus halt, software reset, fenced write, flush, zap shader init, and A8xx overrides.

## Dependencies

- Local generated hardware definitions: `a6xx_enums.xml.h`, `a7xx_enums.xml.h`, `a6xx_perfcntrs.xml.h`, `a7xx_perfcntrs.xml.h`, and `a6xx.xml.h`.
- Core Adreno and GMU headers: `adreno_gpu.h` and `a6xx_gmu.h`.
- Linux kernel primitives are pulled indirectly through those headers and used by structures (`atomic_t`, `spinlock_t`, `timer_list`, GEM objects, I/O memory pointers).

## Integration Points

- `a6xx_gpu.c` owns most functions declared here and relies on all structure fields for init, submit, IRQ, PM, and recovery.
- `a6xx_gmu.c` embeds and manipulates `a6xx_gpu->gmu`, calls `a6xx_gpu_sw_reset()`, and depends on `a6xx_info` catalog fields.
- `a6xx_preempt.c` uses the preemption records, buffers, state enum, postamble, and submitqueue prototypes.
- `a6xx_gpu_state.c` consumes GPU-state prototypes and struct fields such as GMU buffers and generation state.
- A8xx-specific code reuses the same base state while overriding selected callbacks declared here.

## Risks

- `struct a6xx_gpu` is a shared private contract across several implementation files; field lifetime changes can break PM, preemption, crash capture, or destruction.
- Preemption record layout is firmware-visible and must remain exactly compatible with CP expectations.
- `a6xx_in_preempt()` ordering is part of the lockless ring flush protocol; weakening barriers could race WPTR writes with context switch state.
- Protected-register macros encode hardware bitfields; wrong ranges can either block required CP access or expose privileged registers.
- The A8xx prototypes in an A6xx header are intentional reuse but increase coupling between generations.

## Test/Build Signals

- Build signal: all implementation files should compile with a single definition of `struct a6xx_gpu` and matching prototypes.
- Preemption signal: multi-ring configurations exercise `a6xx_preempt_state`, preempt BOs, pseudo-register emission, and postamble fields.
- PM/init signal: devices with and without full GMU exercise `a6xx_gmu` fields, LLCC helpers, and wrapper/full function tables.
- Crash-state signal: `CONFIG_DRM_MSM_GPU_STATE` builds must resolve `a6xx_show()`, `a6xx_gpu_state_get()`, and `a6xx_gpu_state_put()`.
