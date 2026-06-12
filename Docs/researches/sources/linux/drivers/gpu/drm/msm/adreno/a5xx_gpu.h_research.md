# Research: sources/linux/drivers/gpu/drm/msm/adreno/a5xx_gpu.h

## Purpose

This header defines the private A5xx GPU state, preemption record layout, preemption state machine, helper macros, and exported A5xx helper functions. It is the shared contract between the main A5xx backend, power code, preemption code, and debugfs code.

## Important APIs/Data Structures

- `struct a5xx_gpu` embeds `struct adreno_gpu` and stores PM4/PFP/GPMU firmware BOs and IOVAs, leakage data, current/next rings, preemption BOs/records/counters, preemption state/lock/timer, shadow RPTR BO, and `has_whereami`.
- `enum preempt_state` describes the lockless preemption states: `PREEMPT_NONE`, `START`, `ABORT`, `TRIGGERED`, `FAULTED`, and `PENDING`.
- `struct a5xx_preempt_record` defines the CPU-visible portion of the 64 KiB CP preemption record.
- `A5XX_PREEMPT_RECORD_SIZE`, `A5XX_PREEMPT_COUNTER_SIZE`, and `A5XX_PREEMPT_RECORD_MAGIC` define shared-memory layout constants.
- `spin_usecs()` is a polling helper for register readiness.
- `shadowptr()` computes per-ring shadow RPTR GPU addresses.
- Function declarations expose power, GPMU firmware, HWCG, preemption, idle, and flush helpers across A5xx implementation files.

## Control Flow

The header defines the data that flows through A5xx initialization and runtime. `a5xx_gpu_init()` allocates and initializes the wrapper. `a5xx_ucode_load()` populates firmware and shadow fields. `a5xx_preempt_init()` fills preemption arrays and initializes synchronization. Submit and IRQ paths check `a5xx_in_preempt()` to decide whether hardware WPTR updates are safe.

## Dependencies

The header depends on `adreno_gpu.h` for shared GPU/GEM types and `a5xx.xml.h` for register definitions. It conditionally declares debugfs setup under `CONFIG_DEBUG_FS`.

## Integration Points

`a5xx_gpu.c`, `a5xx_power.c`, `a5xx_preempt.c`, and `a5xx_debugfs.c` all include this header and share `struct a5xx_gpu`. The preemption record layout must match CP microcode expectations. The function declarations are wired into `a5xx_gpu_funcs` and generation-local calls, while catalog code references `a5xx_gpu_funcs`.

## Risks

The preemption record is a hardware ABI. Field order, size, and magic value must not drift from CP firmware expectations. `a5xx_in_preempt()` treats `PREEMPT_ABORT` as non-preempting, which is part of a race-avoidance protocol with submit-side WPTR updates. Firmware BO and preemption BO lifetime is spread across multiple files, so cleanup must stay coordinated. `spin_usecs()` busy-waits and must be used only for short hardware readiness windows.

## Test/Build Signals

Compilation validates all cross-file declarations and XML register dependencies. Runtime validation includes successful multi-ring preemption buffer setup, correct shadow pointer updates when `WHERE_AM_I` is supported, and clean cleanup through `a5xx_destroy()`/`a5xx_preempt_fini()`. No standalone tests exist for this header.
