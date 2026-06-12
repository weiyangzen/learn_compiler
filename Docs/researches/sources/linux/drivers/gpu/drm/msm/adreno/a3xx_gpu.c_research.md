# Research: sources/linux/drivers/gpu/drm/msm/adreno/a3xx_gpu.c

## Purpose

This file implements the Adreno A3xx generation backend for DRM/MSM. It handles command submission, hardware initialization, VBIF tuning, OCMEM-backed GMEM setup for selected chips, interrupt handling, idle/recovery, performance counters, GPU busy sampling, register dumps, and the A3xx function table.

## Important APIs/Data Structures

- `a3xx_submit()` emits A3xx CP packets for command buffers, HLSQ flush, idle wait, cache flush timestamp, and fence interrupt.
- `a3xx_hw_init()` programs chip-specific VBIF settings, RBBM/UCHE/hang-detection registers, clock gating, OCMEM GMEM base, perf counters, access protection, firmware upload, ringbuffer control, and CP queue thresholds.
- `a3xx_me_init()` emits `CP_ME_INIT` and waits for idle.
- `a3xx_irq()` acknowledges `REG_A3XX_RBBM_INT_0_STATUS` and retires completed work.
- `a3xx_gpu_busy()` reads `REG_A3XX_RBBM_PERFCTR_RBBM_1_LO` and reports the core clock rate as the sample rate.
- `perfcntrs[]` exposes SP ALU counters for the common perf counter path.
- `a3xx_registers[]` and `a3xx_gpu_state_get()` support debug and devcoredump capture.

## Control Flow

`a3xx_gpu_init()` allocates `struct a3xx_gpu`, assigns perf counters and register ranges, initializes the common Adreno GPU for one ring, optionally allocates OCMEM for A330/A305B, gets interconnect paths, and sets bandwidth to a maximum-rate approximation. `a3xx_hw_init()` then chooses a VBIF sequence based on chip predicates, configures common RBBM/UCHE/perf state, programs CP protection ranges, calls `adreno_hw_init()`, sets the ringbuffer base/control, uploads PM4/PFP firmware, starts the ME, and runs the ME init packet.

Submission skips IB target buffers and redundant context restore buffers, emits `CP_INDIRECT_BUFFER_PFD` for real command buffers, writes the sequence number, flushes HLSQ lazy state, waits for idle, emits a `CACHE_FLUSH_TS` event with IRQ, and updates the write pointer. Recovery prints scratch registers, optionally dumps registers, soft-resets RBBM, and delegates to shared recovery.

## Dependencies

The file depends on `a3xx_gpu.h`, A3xx XML register definitions, common Adreno helpers, ringbuffer packet macros, OCMEM helpers, Linux interconnect APIs (`devm_of_icc_get`, `icc_set_bw`), clock APIs for busy sample rate, and firmware blobs referenced by the catalog.

## Integration Points

Catalog entries in `a3xx_catalog.c` select this function table and supply firmware, revision, and GMEM size. OCMEM initialization integrates with the Adreno OCMEM helper and is used to program `REG_A3XX_RB_GMEM_BASE_ADDR`. The `.create_vm = adreno_create_vm` hook uses the shared VM path rather than the A2xx GPUMMU path. Debug and crash reporting reuse `adreno_show()` and `adreno_gpu_state_put()`.

## Risks

The chip-specific VBIF branches call `BUG()` for unrecognized A3xx variants, so catalog mismatch can crash rather than fail gracefully. IRQ handling contains a TODO and only clears/retires, giving less diagnostic detail than later generations. OCMEM and interconnect paths are runtime platform dependencies; missing required `gfx-mem` ICC causes init failure, while optional `ocmem` may be absent. Firmware upload skips the first dword of each firmware blob, so blob format assumptions are strict.

## Test/Build Signals

Build validation requires A3xx register headers, OCMEM helper declarations, and interconnect APIs. Runtime success is visible through GPU probe, firmware upload logs, successful hardware idle after `a3xx_me_init()`, fence retirement after submits, and no unexpected RBBM interrupt storms. Useful targeted tests include A305/A306/A320/A330 initialization paths, OCMEM allocation on A330/A305B, and devfreq busy-cycle sampling.
