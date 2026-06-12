# Research: sources/linux/arch/arm64/include/asm/vmalloc.h

## Purpose
- Implements ARM64-specific vmap and vmalloc tuning hooks, especially around huge mappings and contiguous PTE mappings.

## Important APIs/data structures
- `arch_vmap_pud_supported()` and `arch_vmap_pmd_supported()` report large-mapping support.
- `arch_vmap_pte_range_map_size()`, `arch_vmap_pte_range_unmap_size()`, and `arch_vmap_pte_supported_shift()` choose between base pages and contiguous-PTE mappings.
- `arch_vmap_pgprot_tagged()` applies ARM64 tagged-memory attributes to vmalloc protections.

## Control flow
- When huge vmap is enabled, the helper code checks alignment, size, and physical contiguity before allowing `CONT_PTE` mappings; otherwise callers fall back to standard pages.
- Unmap sizing mirrors the map choice by testing `PTE_CONT`.

## Dependencies
- Depends on page and pgtable definitions such as `CONT_PTE_SIZE`, `PFN_PHYS()`, `pte_valid_cont()`, and tagged page-protection helpers.

## Integration points
- Consumed by generic vmalloc and vmap code to decide how ARM64 page tables should represent virtual mappings.

## Risks
- Alignment bugs here can create invalid contiguous mappings that look superficially valid but break TLB semantics.
- The tagged page-protection hook affects MTE-tagged vmalloc mappings, so regressions can impact debugging or sanitization features.

## Test/build signals
- Large parts of the surface are gated by `CONFIG_HAVE_ARCH_HUGE_VMAP`; successful build in both configurations is a useful signal.
