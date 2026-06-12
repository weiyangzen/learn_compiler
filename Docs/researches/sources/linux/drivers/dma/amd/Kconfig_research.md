# Research: sources/linux/drivers/dma/amd/Kconfig

## Purpose
This file defines the AMD-specific DMA controller configuration options that are sourced from the main DMA Kconfig menu. It covers PTDMA, AE4DMA, and QDMA.

## Important APIs/Data Structures
- `config AMD_AE4DMA`
- `config AMD_PTDMA`
- `config AMD_QDMA`
- Dependency and selection relationships:
  - `AMD_AE4DMA` depends on `AMD_PTDMA`
  - all three select `DMA_ENGINE`
  - all three select `DMA_VIRTUAL_CHANNELS`, with `AMD_QDMA` also selecting `REGMAP_MMIO`

## Control Flow
- The file is purely declarative.
- Enabling PTDMA makes the basic AMD pass-through DMA engine available on `X86_64 && PCI`.
- Enabling AE4DMA layers a newer queue-based AMD engine on top of PTDMA support.
- Enabling QDMA selects the AMD queue-based DMA subsystem separately.

## Dependencies
- Consumed by `drivers/dma/Kconfig` through `source`.
- Paired with `drivers/dma/amd/Makefile` for actual object inclusion.

## Integration Points
- The help text documents a shared intended use case: AMD Non-Transparent Bridge style memory/IO copy rather than generic peripheral DMA.
- The dependency `AMD_AE4DMA -> AMD_PTDMA` explains why AE4 reuses PTDMA infrastructure in source code.

## Risks
- The asymmetry between `AMD_AE4DMA` and `AMD_PTDMA` dependencies is intentional but easy to break if changed casually.
- `AMD_PTDMA` is `X86_64`-only here, while `AMD_AE4DMA` allows `COMPILE_TEST`; that can expose partial build-only coverage paths.

## Test/Build Signals
- Kernel config visibility under the DMA menu is the primary signal.
- Build fan-out continues in `drivers/dma/amd/Makefile`.
