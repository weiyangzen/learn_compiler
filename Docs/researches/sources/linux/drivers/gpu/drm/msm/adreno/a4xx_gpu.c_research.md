# Research: sources/linux/drivers/gpu/drm/msm/adreno/a4xx_gpu.c

## Purpose

This file implements the DRM/MSM backend for Adreno A4xx GPUs. It covers command submission, hardware initialization, clock gating, OCMEM-backed GMEM, protected register ranges, firmware upload, interrupt handling, runtime power management quirks, timestamp/busy sampling, state capture, and the exported function table.

## Important APIs/Data Structures

- `a4xx_submit()` emits A4xx command-buffer packets using `CP_INDIRECT_BUFFER_PFE`, HLSQ flush, idle wait, and `CACHE_FLUSH_TS` fence signaling.
- `a4xx_enable_hwcg()` programs hardware clock-gating registers with A405/A420/A430 differences.
- `a4xx_hw_init()` is the main register sequence for VBIF, RBBM, UCHE, CP protection, interrupts, ringbuffer, PM4/PFP firmware, and ME init.
- `a4xx_pm_resume()` and `a4xx_pm_suspend()` wrap common PM with A430 SP/TP power-collapse control.
- `a4xx_irq()` handles interrupt clearing and logs CP protected-mode faults.
- `a4xx_get_timestamp()` reads CP perf counter 0; `a4xx_gpu_busy()` reads RBBM busy cycles.
- `a4xx_registers` and `a405_registers` provide variant-specific dump ranges.

## Control Flow

`a4xx_gpu_init()` allocates `struct a4xx_gpu`, initializes common Adreno state for one ring, chooses the register dump table, allocates OCMEM, sets a UCHE trap base, obtains interconnect paths, and sets bandwidth to a maximum-rate approximation. `a4xx_hw_init()` selects a VBIF setup branch based on A405/A420/A430, configures busy counters and hang detection, programs GMEM base from OCMEM, enables performance counters, writes UCHE trap registers, enables HWCG, applies timing workarounds, writes CP protection ranges, calls `adreno_hw_init()`, configures the ringbuffer, uploads PM4/PFP firmware, clears ME halt, and runs `a4xx_me_init()`.

The submit path follows the A3xx pattern but uses A4xx register names and packets. Recovery dumps scratch registers, optionally dumps register state, performs RBBM software reset, and delegates to shared recovery. IRQ handling clears all reported interrupts and retires completed work.

## Dependencies

The file depends on `a4xx_gpu.h`, A4xx XML register definitions, Adreno shared helpers, OCMEM helpers, Linux interconnect APIs, ringbuffer macros, clock APIs, and firmware provided by catalog entries.

## Integration Points

`a4xx_catalog.c` supplies this file's function table, firmware names, GMEM sizes, and chip revisions. OCMEM state is shared through `struct a4xx_gpu`. The `.get_timestamp` generation hook exposes the CP always-count perf counter to common code. Debug/devcoredump use register arrays and `adreno_show()`.

## Risks

Initialization is very chip-specific and uses `BUG()` for unsupported variants. A430 has special power sequencing and early patch-level clock-gating behavior; incorrect predicate results may cause hangs or power collapse failures. OCMEM allocation is required in this implementation, so platform OCMEM issues can block probe. `a4xx_irq()` only decodes protected-mode faults; other error bits are cleared with limited diagnostics. UCHE trap base and CP protection values are hard-coded and security-sensitive.

## Test/Build Signals

Build coverage requires A4xx register headers, OCMEM, ICC, and common Adreno APIs. Runtime validation includes successful OCMEM setup, firmware upload, idle after ME init, clean suspend/resume on A430, interrupts retiring fences, and timestamp/busy sampling. Debug validation should compare A405 and non-A405 register dumps because their dump tables differ.
