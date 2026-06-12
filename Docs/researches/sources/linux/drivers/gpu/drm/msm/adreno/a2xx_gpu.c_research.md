# Research: sources/linux/drivers/gpu/drm/msm/adreno/a2xx_gpu.c

## Purpose

This file implements the generation-specific DRM/MSM Adreno A2xx GPU backend. It provides command submission, hardware bring-up, interrupt handling, idle/recovery behavior, register dump support, VM creation, and the `adreno_gpu_funcs` dispatch table used by the shared Adreno core. The implementation is intentionally close to the hardware programming sequence: most logic consists of ringbuffer packet emission and register writes for A200/A220/A225-era command processor, memory hub, and RBBM blocks.

## Important APIs/Data Structures

- `a2xx_submit()` emits CP packet streams for submit command buffers, writes the submit sequence number to `CP_SCRATCH_REG2`, performs idle/cache flush ordering, writes the fence through `CACHE_FLUSH_TS`, triggers `CP_INTERRUPT`, and flushes the ring through `adreno_flush()`.
- `a2xx_hw_init()` is the central hardware initialization routine. It programs soft reset, MMU translation ranges, arbiter/client behavior, interrupts, EDRAM/GMEM sizing, firmware upload, ringbuffer base/control, and CP micro-engine initialization.
- `a2xx_me_init()` writes the `CP_ME_INIT` packet and optionally enables protected mode based on `struct a2xx_gpu::protection_disabled`.
- `a2xx_create_vm()` creates the special A2xx GPUMMU-backed `drm_gpuvm`, rather than using the later shared Adreno SMMU VM path.
- `a2xx_gpu_state_get()`, `a2xx_dump()`, and register range arrays (`a200_registers`, `a220_registers`, `a225_registers`) provide crash/debug capture surfaces.
- `a2xx_gpu_funcs` wires A2xx callbacks into the common `msm_gpu` and `adreno_gpu` frameworks.

## Control Flow

Initialization starts in `a2xx_gpu_init()`: allocate `struct a2xx_gpu`, initialize the shared Adreno GPU for one ring, choose the register dump table by chip variant, and return the base `msm_gpu`. Runtime hardware setup then enters `a2xx_hw_init()`, which resets hardware, configures GPUMMU registers from `a2xx_gpummu_params()`, sets interrupt masks, initializes the Adreno core, configures the ringbuffer, uploads PM4/PFP firmware, starts the CP micro-engine, and waits for `a2xx_me_init()` to idle.

Submission iterates the submit command list, ignoring IB target buffers and conditionally skipping context restore buffers when no context switch occurred. Real command buffers become `CP_INDIRECT_BUFFER_PFD` packets. Completion is signaled by scratch/fence writes plus cache flush and interrupt packets. IRQ handling reads master interrupt status, handles MH/MMU faults, CP interrupts, and RBBM interrupts, then calls `msm_gpu_retire()`.

Recovery dumps scratch registers, optionally dumps full registers under `hang_debug`, performs a soft reset, and delegates final recovery to `adreno_recover()`.

## Dependencies

The file depends on `a2xx_gpu.h`, A2xx XML register definitions, shared MSM GEM/MMU helpers, ringbuffer packet macros, Adreno firmware slots (`ADRENO_FW_PM4`, `ADRENO_FW_PFP`), and common helpers such as `adreno_hw_init()`, `adreno_idle()`, `adreno_flush()`, `adreno_gpu_init()`, `adreno_gpu_cleanup()`, `adreno_dump()`, and `msm_gpu_retire()`.

## Integration Points

The exported `a2xx_gpu_funcs` table is consumed by catalog/platform matching data and ultimately by the DRM/MSM GPU probe path. A2xx VM integration is special: `.create_vm = a2xx_create_vm` routes VM creation through `a2xx_gpummu_new()` and a constrained 16 MiB to 0xfff * 64 KiB GPU VA window. Firmware files must match the catalog entries and be available before `a2xx_hw_init()` uploads them. The register arrays integrate with Adreno debugfs/devcoredump through `adreno_gpu_state_get()` and `.show = adreno_show`.

## Risks

The code is highly register-sequence sensitive. Incorrect GMEM sizing, MMU base/translation error addresses, interrupt masks, or CP protected-mode setup can lead to boot-time GPU faults or hangs. Legacy PM4 firmware with version word zero disables protection support at runtime, so security/debug behavior depends on firmware content. The GPUMMU VA window is small and custom; misuse of VM range assumptions from newer generations could break A2xx. IRQ handling logs non-RB CP interrupts but does not deeply classify every error, so some faults may only surface through generic recovery. Idle waits are timeout based and contain a TODO about whether reset should happen directly on idle timeout.

## Test/Build Signals

This file has no local unit tests. Build coverage requires compiling the DRM/MSM Adreno driver with A2xx register headers and firmware enum definitions available. Runtime signals include successful GPU probe, successful firmware upload, absence of MMU/CP/RBBM warnings in `a2xx_irq()`, fence retirement through `msm_gpu_retire()`, and usable devcoredump/debug register capture. A useful targeted validation is command submission on A200/A220/A225 hardware or emulation, plus fault injection that exercises MH page-fault logging and recovery.
