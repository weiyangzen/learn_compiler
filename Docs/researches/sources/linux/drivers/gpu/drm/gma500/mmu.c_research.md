# Research: sources/linux/drivers/gpu/drm/gma500/mmu.c

## Purpose
Implements the SGX-side MMU page directory/page table manager for GMA500. It allocates page directories, maps physical page sequences or page arrays into GPU virtual addresses, removes mappings, and flushes SGX BIF/TLB state.

## Important APIs/Data Structures
Public APIs include `psb_mmu_driver_init()`, `psb_mmu_driver_takedown()`, `psb_mmu_alloc_pd()`, `psb_mmu_free_pagedir()`, `psb_mmu_set_pd_context()`, `psb_mmu_insert_pfn_sequence()`, `psb_mmu_insert_pages()`, `psb_mmu_remove_pfn_sequence()`, `psb_mmu_remove_pages()`, `psb_mmu_flush()`, and `psb_mmu_get_default_pd()`. Core structures are `psb_mmu_driver`, `psb_mmu_pd`, and `psb_mmu_pt`.

## Control Flow
Driver init allocates the default page directory, initializes locks, clears SGX BIF faults, detects `clflush`, and records the original BIF control register. Inserts allocate page tables on demand, write PTEs, increment per-table counts, flush CPU cache lines when the directory is bound to hardware, then flush the MMU. Removes invalidate PTEs, decrement counts, free empty page tables, and flush.

## Dependencies
Depends on highmem mapping helpers, vmalloc, x86 `clflush`/`cpuid`, SGX register access macros from `psb_drv.h`, and MMU constants from `psb_drv.h`.

## Integration Points
`psb_drv.c` creates the MMU during driver load, maps stolen memory into the default PD, binds default and page-fault PD contexts, and tears it down at unload.

## Risks
Insert failure after partial mapping does not roll back already incremented PTE counts. Remove paths can decrement counts without validating that entries were previously valid. Hardware flushing depends on `hw_context != -1`, making unbound PD behavior different from bound PD behavior.

## Test/Build Signals
Build requires x86 cache feature symbols and SGX register macros. Runtime signals are successful driver load, no SGX BIF faults after stolen-memory mapping, and clean unload after removing default PD mappings.
