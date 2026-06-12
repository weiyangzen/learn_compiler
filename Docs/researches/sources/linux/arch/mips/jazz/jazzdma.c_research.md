# Research: sources/linux/arch/mips/jazz/jazzdma.c

## Purpose
Implements the Jazz virtual DMA translation layer for the R4030, including page-table allocation, logical-to-physical mappings, and per-channel DMA enable/control helpers.

## Important APIs/Data Structures
Key entry points are `vdma_init`, `vdma_alloc`, `vdma_free`, `vdma_phys2log`, `vdma_log2phys`, `vdma_stats`, and `vdma_enable`, plus the global DMA page table `pgtbl` and its `VDMA_PGTBL_ENTRY` records.

## Control Flow
At `arch_initcall` time the code allocates an uncached translation table, initializes one-to-one mappings, and programs the R4030 base/limit registers. Allocation then uses a first-fit scan to reserve contiguous logical pages, writes updated translation entries, invalidates the hardware table, and later translation helpers resolve in either direction.

## Dependencies
Depends on Jazz/R4030 register definitions, DMA cache maintenance, memory allocation (`__get_free_pages`), spinlocks, and the `asm/jazzdma.h` table formats and constants.

## Integration Points
Integrated by Jazz device drivers that need DMA logical addresses, by platform DMA setup, and by R4030 hardware state programmed through memory-mapped control registers.

## Risks
This code sits on a fragile hardware-specific address-translation scheme. Allocation limits, missing invalidation, bad physical-address assumptions, or races around the shared page table can break DMA or corrupt memory silently.

## Test/Build Signals
Build signal is successful export of the `vdma_*` symbols. Runtime signals are boot messages about R4030 DMA page-table initialization and correct DMA behavior from Jazz SCSI/Ethernet devices.
