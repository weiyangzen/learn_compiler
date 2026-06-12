# Research: sources/linux/arch/m68k/include/asm/dvma.h

## Purpose
This header defines the DVMA mapping interface and Sun3/Sun3x-specific DVMA register and descriptor layout used by m68k DMA-capable devices.

## Important APIs/Data Structures
The generic API includes `dvma_init`, `dvma_map_iommu`, `dvma_map_align`, `dvma_malloc_align`, `dvma_unmap`, `dvma_free`, and convenience macros like `dvma_malloc`, `dvma_map`, and `dvma_map_vme`. Sun3-specific helpers define `dvma_vtop`, `dvma_ptov`, and related conversions. Sun3x adds `struct sparc_dma_registers`, `enum dvma_rev`, `struct Linux_SBus_DMA`, `dma_chain`, and a large set of DMA controller state macros such as `DMA_IRQ_P`, `DMA_BEGINDMA_W`, `DMA_IRQ_ENTRY`, and `DMA_RESET`.

## Control Flow
The file uses compile-time branching on `CONFIG_SUN3` to select very different DVMA models. Runtime control flow in consumers generally allocates or maps a DVMA buffer, programs DMA registers using the exported macros, wraps interrupt entry/exit with the required DMA helper macros, and later unmaps or frees the region.

## Dependencies
It depends on architecture configuration, Sun platform DMA hardware, and types like `struct linux_sbus_device` declared elsewhere.

## Integration Points
This header is the glue between Sun m68k device drivers and the DVMA/IOMMU infrastructure, especially onboard SCSI and VME-related DMA paths.

## Risks
The interface mixes generic allocation/mapping services with highly device-specific Sun3x DMA register semantics, which makes misuse easy. The comments explicitly warn that some DMA chips require strict interrupt-entry/exit handling.

## Test/Build Signals
Signals include successful build of Sun DVMA users and correct runtime DMA transfers, interrupt handling, and buffer mapping on Sun3 and Sun3x hardware.
