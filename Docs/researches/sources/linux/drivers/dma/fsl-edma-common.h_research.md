# Research: sources/linux/drivers/dma/fsl-edma-common.h

## Purpose
This header is the shared hardware/software contract for the Freescale/NXP eDMA driver family. It centralizes register bit definitions, TCD layouts, per-channel/per-engine state objects, endianness-aware MMIO accessors, tracing hooks, and the common-function prototypes used by the platform wrapper and trace implementation.

## Important APIs/Data Structures
- Register and bit macros such as `EDMA_CR_*`, `EDMA_TCD_*`, `EDMA_V3_*`, and driver feature flags (`FSL_EDMA_DRV_*`) define the full controller/TCD programming model.
- `struct fsl_edma_hw_tcd` and `struct fsl_edma_hw_tcd64` model 32-bit and 64-bit transfer-control descriptors.
- `struct fsl_edma3_ch_reg` models the split-register per-channel layout used by newer controller generations.
- `struct edma_regs` aggregates the controller-wide MMIO register pointers used by the common code.
- `struct fsl_edma_chan` is the key per-channel runtime state object: `virt_dma_chan`, current descriptor pointer, slave config, TCD pool, mapped peripheral address state, clock/IRQ hooks, PM-domain state, and channel personality flags.
- `struct fsl_edma_desc` wraps one virt-dma descriptor plus a flexible array of software-owned TCD buffers.
- `struct fsl_edma_drvdata` defines SoC-specific register layout, feature flags, mux offsets, and IRQ setup callback.
- `struct fsl_edma_engine` is the top-level DMAEngine object with mapped bases, clocks, mutex, register pointers, channel mask, and flexible array of channels.
- Inline accessor macros and functions (`edma_readl`, `edma_writeq`, `edma_read_tcdreg`, `edma_write_tcdreg`, `fsl_edma_get_tcd_to_cpu`, `to_fsl_edma_chan`) are the core API consumed by the common and platform code.

## Control Flow
This header supports the full eDMA lifecycle:
1. Probe allocates `struct fsl_edma_engine`, chooses one `fsl_edma_drvdata` variant, maps MMIO, and initializes each `fsl_edma_chan`.
2. Common prep code allocates `struct fsl_edma_desc` and fills one or more software TCDs.
3. Submission code copies a software TCD into hardware registers using the typed accessor macros.
4. IRQ paths use the register helpers and feature flags to decode completion/error state for the current controller generation.
5. Tracing code can log raw MMIO and TCD programming via the tracepoint hooks included at the bottom of the header.

## Dependencies
- DMA direction and platform-device types from core Linux headers.
- Virt-dma support from `"virt-dma.h"`.
- Tracepoint definitions from `"fsl-edma-trace.h"`.
- Generic I/O helpers and endianness conversions from the Linux MMIO layer.

## Integration Points
- Included by `fsl-edma-common.c`, `fsl-edma-main.c`, and `fsl-edma-trace.c`.
- Connects SoC-specific probe logic to generic descriptor programming through `struct fsl_edma_drvdata`.
- Exposes common function prototypes used as DMAEngine entry points by the platform wrapper.

## Risks
- The header carries a lot of architecture policy. Mis-set `FSL_EDMA_DRV_*` flags would cause the implementation to use the wrong register model, TCD width, muxing path, or IRQ strategy.
- Typed TCD access relies on `_Generic` macros and exact struct layouts; mistakes here would be subtle and hardware-facing.
- Endianness handling is intentionally abstracted, so bypassing these helpers would be unsafe on big-endian or swapped-offset variants.

## Test/Build Signals
- Strong build signal: any inconsistency between this header and the common/platform C files should compile-break quickly.
- Runtime signals include correct MMIO traces, correct TCD register programming on both 32-bit and 64-bit variants, and correct behavior across split and non-split register layouts.
