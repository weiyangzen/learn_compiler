# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_regs.h

## Purpose
Defines register offsets, bit fields, commands, interrupt masks, job-slot registers, MMU address-space registers, and low-level MMIO helpers for the Panfrost driver.

## Important APIs and Data Structures
The file is macro-only. Key groups include GPU identity and feature registers, GPU interrupt bits such as `GPU_IRQ_FAULT`, `GPU_IRQ_PERFCNT_SAMPLE_COMPLETED`, and `GPU_IRQ_CLEAN_CACHES_COMPLETED`, command values such as `GPU_CMD_SOFT_RESET`, `GPU_CMD_PERFCNT_SAMPLE`, and cache-clean commands, performance counter registers and config helpers, power-state bitmap registers, job-slot accessors like `JS_HEAD_LO(n)` and `JS_COMMAND(n)`, MMU interrupt and AS register accessors, LPAE/AArch64 translation macros, fault status masks, and `gpu_write()`/`gpu_read()` wrappers.

## Control Flow
There is no runtime control flow; consumers compose register addresses and bit masks, then perform `readl()`/`writel()` through `gpu_read` and `gpu_write`. The accessor macros encode hardware layout assumptions that drive control flow in GPU, MMU, job, reset, and perfcnt code.

## Dependencies
Depends on kernel bit macros such as `BIT()` and `GENMASK()` being available through including translation units. It assumes the caller has a device object with an `iomem` member compatible with `dev->iomem + reg`.

## Integration Points
Included throughout the Panfrost driver for feature discovery, interrupts, power transitions, job submission, MMU programming, fault decoding, performance counters, and cache maintenance. `panfrost_perfcnt.c` uses the perfcnt and GPU command definitions directly.

## Risks
Incorrect offsets or masks can cause writes to the wrong hardware registers. The 64-bit register pattern is represented as low/high 32-bit pairs, so consumers must preserve ordering and atomicity expectations. Some implementation-specific config bits overlap across GPU generations and must be applied only with model or issue checks.

## Test and Build Signals
Build failures usually appear as missing macro definitions in consumer files. Runtime signals include successful GPU init, job execution, MMU fault reporting, reset completion, and performance-counter sampling across supported Mali generations.
