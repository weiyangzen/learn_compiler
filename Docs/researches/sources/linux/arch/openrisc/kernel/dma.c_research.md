# Research: sources/linux/arch/openrisc/kernel/dma.c

## Purpose
Implements OpenRISC DMA cache-coherency helpers, especially the logic that toggles page-cacheability and flushes mappings for non-coherent DMA.

## Important APIs/Data Structures
- functions: `page_set_nocache`, `page_clear_nocache`, `arch_dma_clear_uncached`, `arch_sync_dma_for_device`
- data structures/types: `struct mm_walk`, `struct mm_walk_ops`, `enum dma_data_direction`

## Control Flow
The code walks pages involved in a DMA mapping, toggles page cacheability when required, and flushes or invalidates caches so the device and CPU observe consistent contents.

## Dependencies
- Direct includes: `linux/dma-map-ops.h`, `linux/pagewalk.h`, `asm/cpuinfo.h`, `asm/cacheflush.h`, `asm/spr_defs.h`, `asm/tlbflush.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `page_set_nocache`, `page_clear_nocache`, `arch_dma_clear_uncached`, `arch_sync_dma_for_device`.
- Hooks into generic kernel subsystems such as scheduling, tracing, MM, clockevents, device tree, or module loading depending on the specific entry points in this file.

## Risks
The main risks are architecture-specific drift and weak test coverage: low-level code here often compiles cleanly even when register assumptions, memory ordering, or ABI details are wrong.

## Test/Build Signals
Useful signals are clean compilation with the surrounding architecture config enabled and runtime exercise of the subsystem paths this file implements.
