# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/falcon/base.c

## Purpose
- Provides common Falcon microcontroller helpers for DMA/PIO IMEM and DMEM transfers, memory load helpers, constructor/destructor handling, and utility queries.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Important functions include `nvkm_falcon_intr_retrigger`, `nvkm_falcon_riscv_active`, `nvkm_falcon_dma`, `nvkm_falcon_dma_wr`, `nvkm_falcon_pio`, `nvkm_falcon_pio_rd`, `nvkm_falcon_pio_wr`, `nvkm_falcon_load_imem`, `nvkm_falcon_load_dmem`, `nvkm_falcon_start`, plus 6 more.

## Control Flow
- Callers select DMA or PIO helpers from `falcon->func`, validate alignment, transfer chunks, and poll completion where the hardware requires it.
- Constructor/destructor and memory-load helpers provide common setup while chip files supply register operations.

## Dependencies
- Includes `priv.h`, `subdev/mc.h`, `subdev/timer.h`, `subdev/top.h`.
- Relies on NVKM core/device/subdev helpers, firmware blobs, and Falcon register/queue abstractions visible through the included headers.

## Integration Points
- Shared by SEC2, ACR high-secure firmware loading, and other falcon-backed engines that need memory transfer, reset, firmware boot, or queue services.
- The callback tables in chip files are installed into engine/subdev-specific Falcon instances.

## Risks
- PIO/DMA transfers require exact alignment, register sequencing, and timeout handling; silent truncation can leave firmware partially loaded.
- Queue sequence ownership is concurrency-sensitive because callbacks, waits, and interrupts share the same ring state.
- Timeout paths are important test points because hardware or firmware stalls otherwise look like ordinary initialization failures.

## Test/Build Signals
- Build coverage should include at least one falcon-backed engine so shared helper symbols are referenced.
- Runtime signals include firmware memory transfer traces, queue command completion, message callbacks, reset/boot polling, and timeout diagnostics.
