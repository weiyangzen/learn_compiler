# Research: sources/linux/drivers/dma/amd/ae4dma/Makefile

## Purpose
This file defines how the AE4DMA driver object is composed. It is the build manifest for the AMD AE4DMA PCI driver.

## Important APIs/Data Structures
- Top-level object: `ae4dma.o`
- Object composition:
  - `ae4dma-objs := ae4dma-dev.o`
  - `ae4dma-$(CONFIG_PCI) += ae4dma-pci.o`

## Control Flow
- If `CONFIG_AMD_AE4DMA` is enabled, Kbuild produces `ae4dma.o`.
- `ae4dma-dev.o` is always part of that composite object.
- `ae4dma-pci.o` is only linked in when PCI support is enabled.

## Dependencies
- `CONFIG_AMD_AE4DMA` from AMD Kconfig.
- Generic `CONFIG_PCI` for the transport-specific probe/remove path.

## Integration Points
- The split between `ae4dma-dev.c` and `ae4dma-pci.c` mirrors the source-level split between engine logic and PCI enumeration.
- The driver reuses PTDMA infrastructure at the C level, but build composition is AE4-specific here.

## Risks
- Because the PCI file is conditional, any accidental non-PCI dependencies inside `ae4dma-dev.o` would break build coverage for non-PCI compile tests.

## Test/Build Signals
- Presence of `ae4dma.o` in build output confirms `CONFIG_AMD_AE4DMA`.
- Presence of `ae4dma-pci.o` inside that link confirms PCI-enabled builds.
