# Research: sources/linux/arch/arm/mm/mm.h

## Purpose
- Collects ARM MM-local constants, flag encodings, data structures, and helper prototypes shared across the ARM memory-management implementation files.

## Important APIs/Data Structures
- Alias and scratch virtual constants `COPYPAGE_MINICACHE`, `COPYPAGE_V6_FROM`, `COPYPAGE_V6_TO`, and `FLUSH_ALIAS_START`.
- VM flags/macros `VM_ARM_SECTION_MAPPING`, `VM_ARM_STATIC_MAPPING`, `VM_ARM_EMPTY_MAPPING`, `VM_ARM_MTYPE`, and `VM_ARM_MTYPE_MASK`.
- Shared structures `struct mem_type` and `struct static_vm`.
- Helper declarations `set_top_pte`, `get_top_pte`, and `dma_contiguous_remap`, plus exported DMA zone limits under `CONFIG_ZONE_DMA`.

## Control Flow
- This header contributes no runtime flow; it defines the shared contracts that let `mmu.c`, `ioremap.c`, `flush.c`, `copypage-*`, and DMA code talk about mapping types and temporary alias slots consistently.

## Dependencies
- Includes list/vmalloc/pgtable infrastructure used by the local structures.
- Relies on architecture page-table type definitions from the ARM include tree.

## Integration Points
- Central private header for the `arch/arm/mm` subtree.
- Its mem-type definitions are populated in `mmu.c` and then consumed by `ioremap.c`, DMA remapping, and executable/normal memory mapping helpers.

## Risks
- Changing constants or flags here can silently desynchronize multiple translation units that manipulate shared scratch mappings or vmalloc metadata.
- It is especially easy to break temporary alias users (`flush.c`, `copypage-*`) with seemingly local address-slot edits.

## Test/Build Signals
- Build failures usually span multiple ARM MM files at once because this header is shared widely within the subtree.
- Runtime problems can appear as wrong memory-type selection, alias-slot collisions, or misclassified static mappings.
