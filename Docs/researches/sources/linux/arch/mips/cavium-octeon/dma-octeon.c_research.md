# Research: sources/linux/arch/mips/cavium-octeon/dma-octeon.c

## Purpose
Implements Octeon DMA address translation across hole/gen1/gen2/big-address modes and sizes SWIOTLB according to the platform memory map.

## Important APIs/Data Structures
- Key functions: `octeon_hole_phys_to_dma()`, `octeon_hole_dma_to_phys()`, `octeon_gen1_phys_to_dma()`, `octeon_gen1_dma_to_phys()`, `octeon_gen2_phys_to_dma()`, `octeon_gen2_dma_to_phys()`, `octeon_big_phys_to_dma()`, `octeon_big_dma_to_phys()`, `octeon_pci_dma_init()`, `phys_to_dma()`
- Data structures/types: `struct octeon_dma_map_ops`, `struct device`

## Control Flow
Translation helpers convert between physical and DMA addresses for each addressing scheme. `octeon_pci_dma_init()` chooses the active PCI DMA mapping mode. `plat_swiotlb_setup()` scans memory ranges, applies Octeon-generation-specific rules, and initializes SWIOTLB with an appropriate size.

## Dependencies
- Headers: `<linux/dma-direct.h>`, `<linux/memblock.h>`, `<linux/swiotlb.h>`, `<linux/types.h>`, `<linux/init.h>`, `<linux/mm.h>`, `<asm/bootinfo.h>`, `<asm/octeon/octeon.h>`, `<linux/pci.h>`, `<asm/octeon/pci-octeon.h>`, `<asm/octeon/cvmx-npi-defs.h>`, `<asm/octeon/cvmx-pci-defs.h>`
- Representative call dependencies: `octeon_gen1_phys_to_dma()` -> `octeon_hole_phys_to_dma()`; `octeon_gen1_dma_to_phys()` -> `octeon_hole_dma_to_phys()`

## Integration Points
Feeds DMA-direct, PCI, and USB paths that need stable bus-address translation on Octeon hardware.

## Risks
- It trusts firmware- or flash-supplied metadata, so corrupt boot data can mis-size memory or mis-describe the board.

## Test/Build Signals
- Runtime signal: DMA-capable devices depend on SWIOTLB initialization succeeding during early boot.
