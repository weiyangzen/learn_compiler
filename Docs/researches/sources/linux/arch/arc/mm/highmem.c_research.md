# Research: sources/linux/arch/arc/mm/highmem.c

## Purpose
Sets up ARC highmem kmap/pkmap page tables and documents the architecture-specific constraints around temporary and permanent highmem mappings.

## Important APIs/Data Structures
- `alloc_kmap_pgtable()` allocates a low-memory PTE page and wires it into `init_mm`.
- `kmap_init()` validates mapping-size assumptions and initializes `pkmap_page_table` plus the fixmap page table.

## Control Flow
- At init time, `kmap_init()` performs several `BUILD_BUG_ON()` checks for address-space and slot limits.
- It then allocates one page table for `PKMAP_BASE` and one for `FIXMAP_BASE`.

## Dependencies
- Enabled only with `CONFIG_HIGHMEM`.
- Depends on memblock allocation, page-table population helpers, and architecture virtual address layout constants.

## Integration Points
- Called from `setup_arch_memory()` in `init.c`.
- Provides foundational setup for generic highmem `kmap`/`kmap_local` infrastructure on ARC.

## Risks
- ARC shares limited kernel virtual space between vmalloc and kmap regions; layout constants must stay consistent.
- Generic pkmap code assumes a single page table, so slot scaling is intentionally constrained.

## Test/Build Signals
- Build signal is presence only when `CONFIG_HIGHMEM` is enabled.
- Runtime validation includes successful `kmap`/`kmap_local` operations under highmem workloads.
