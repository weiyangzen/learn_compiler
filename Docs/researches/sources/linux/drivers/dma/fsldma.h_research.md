# Research: sources/linux/drivers/dma/fsldma.h

## Purpose
This header defines the Freescale Elo DMA register model, feature flags, hardware/software descriptor layout, per-channel/per-device state, and endian-aware MMIO access helpers used by `fsldma.c`.

## Important APIs/data structures
- Register/bit definitions for mode, status, snoop, and bandwidth control fields such as `FSL_DMA_MR_*`, `FSL_DMA_SR_*`, `FSL_DMA_DGSR_*`, and `FSL_DMA_BCR_MAX_CNT`.
- `struct fsl_dma_ld_hw`: hardware link descriptor format written to DMA-accessible memory.
- `struct fsl_desc_sw`: software descriptor wrapper containing `fsl_dma_ld_hw`, queue links, and `dma_async_tx_descriptor`.
- `struct fsldma_chan_regs`: MMIO layout for per-channel registers.
- `struct fsldma_device`: controller-wide DMAEngine object and channel table.
- `struct fsldma_chan`: per-channel runtime object with descriptor queues, DMA pool, IRQ/tasklet, PM state, and feature callback pointers.
- Conversion/access macros: `to_fsl_chan`, `to_fsl_desc`, `tx_to_fsl_desc`, `FSL_DMA_IN`, `FSL_DMA_OUT`, `DMA_TO_CPU`, `CPU_TO_DMA`.
- Architecture-specific 32/64-bit MMIO helpers (`fsl_ioread*`, `fsl_iowrite*`) with little/big-endian variants.

## Control flow
- There is no executable control flow here; the header shapes how `fsldma.c` performs it.
- Probe code in `fsldma.c` fills `fsldma_device` and `fsldma_chan`, then relies on callback pointers in `struct fsldma_chan` to enable only feature-supported behaviors.
- Submit/cleanup paths rely on `struct fsl_desc_sw` list nodes and `async_tx` embedding defined here.
- MMIO access in `fsldma.c` goes through `FSL_DMA_IN/FSL_DMA_OUT`, which select endianness based on `chan->feature`.

## Dependencies
- Core Linux types from `<linux/device.h>`, `<linux/dmapool.h>`, and `<linux/dmaengine.h>`.
- Architecture-specific low-level accessors on PPC and ARM/ARM64.
- Used directly by [fsldma.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/fsldma.c).

## Integration points
- Exposes the internal ABI between `fsldma.c` register logic and descriptor lifecycle code.
- Encodes controller family differences (`FSL_DMA_IP_85XX`, `FSL_DMA_IP_83XX`) that drive runtime branching in probe, start, halt, and external-control paths.
- Supplies bus width capability mask `FSL_DMA_BUSWIDTHS` consumed when registering the DMAEngine device.

## Risks
- Structure packing/alignment is hardware-sensitive: both `fsl_dma_ld_hw` and `fsl_desc_sw` are forced to 32-byte alignment.
- The header embeds architecture-conditional MMIO helpers; unsupported architectures would fail to build or access registers incorrectly.
- Feature bits combine endianness, IP generation, and external-trigger capabilities in one field, so misuse can cause subtle mode-selection bugs.

## Test/build signals
- The header is build-critical for [fsldma.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/fsldma.c); successful compilation of that driver is the primary signal.
- The presence of PM-only structures behind `CONFIG_PM` indicates suspend/resume support is conditionally compiled and should be covered by PM-enabled builds.
