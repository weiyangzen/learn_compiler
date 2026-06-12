# Research: sources/linux/drivers/dma/ti/Kconfig

## Purpose
This file defines Kconfig entries for Texas Instruments DMA-related drivers under `drivers/dma/ti`. It controls which DMA providers and helper libraries are built and records their architectural dependencies and selected subsystems.

## Important APIs/Data Structures
- `config TI_CPPI41`: enables the CPPI 4.1 DMA engine for AM335x and DA8xx USB use cases.
- `config TI_EDMA`: enables the TI EDMA controller driver and selects virtual channel support and, on some platforms, the DMA crossbar helper.
- `config DMA_OMAP`: enables the TI/OMAP sDMA driver and optional crossbar support.
- `config TI_K3_UDMA`: enables the K3 UDMA driver and selects TI SCI, INTA, ring accelerator, SoC support, and the PSI-L library.
- `config TI_K3_UDMA_GLUE_LAYER`: optional glue layer for non-DMAengine users of K3 UDMA.
- `config TI_K3_PSIL`: hidden tristate library symbol defaulting to `TI_K3_UDMA`.
- `config TI_DMA_CROSSBAR`: hidden boolean used as a helper for crossbar-enabled platforms.

## Control Flow
- Kconfig evaluation gates each driver on architecture or `COMPILE_TEST` support.
- `select` statements pull in DMAengine core, virtual channel helpers, or SoC-specific infrastructure when a driver is enabled.
- Hidden symbols such as `TI_K3_PSIL` and `TI_DMA_CROSSBAR` are activated indirectly by visible driver options.

## Dependencies
- Architecture symbols like `ARCH_OMAP`, `ARCH_DAVINCI`, `ARCH_KEYSTONE`, and `ARCH_K3`.
- Framework options such as `DMA_ENGINE`, `DMA_VIRTUAL_CHANNELS`, `TI_SCI_PROTOCOL`, `TI_SCI_INTA_IRQCHIP`, and `TI_K3_RINGACC`.

## Integration Points
- This file determines whether the source files in this directory are compiled and linked.
- `TI_K3_UDMA` selecting `TI_K3_PSIL` is the build-time path that brings in the PSI-L endpoint map library used by K3 DMA consumers.
- `TI_EDMA` and `DMA_OMAP` selecting `TI_DMA_CROSSBAR` connect the EDMA/SDMA drivers to the crossbar router helper on supported SoCs.

## Risks
- Misstated dependencies would produce either missing symbols at link time or drivers exposed on unsupported platforms.
- `select` can force subsystems on without prompting users, so incorrect `select` relationships would have wide build impact.
- The hidden `TI_K3_PSIL` symbol means downstream users must understand it is enabled indirectly rather than by direct menu selection.

## Test/Build Signals
- Primary signal is successful Kconfig resolution and object inclusion for enabled symbols.
- `COMPILE_TEST` coverage allows cross-architecture build validation even without target hardware.
- Help text documents intended platform scope for sanity checking configuration results.

