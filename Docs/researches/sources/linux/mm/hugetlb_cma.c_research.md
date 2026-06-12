# Research: sources/linux/mm/hugetlb_cma.c

## Purpose
`hugetlb_cma.c` provides CMA-backed allocation support for HugeTLB, especially gigantic huge pages that cannot reliably be allocated through the buddy allocator. It parses boot parameters, reserves per-node CMA areas, allocates/freezes runtime folios from those areas, and optionally forces HugeTLB gigantic allocations to use CMA only.

## Important APIs/data structures
- `hugetlb_cma[MAX_NUMNODES]` stores per-node CMA areas declared for HugeTLB.
- `hugetlb_cma_size_in_node[]` and `hugetlb_cma_size` store parsed per-node and total reservation sizes.
- `hugetlb_cma_only` is set by `hugetlb_cma_only=` and makes gigantic allocation exclusive to CMA.
- `hugetlb_cma_alloc_frozen_folio()` allocates a frozen compound folio from node-local CMA, falling back to allowed nodes unless `__GFP_THISNODE` is set.
- `hugetlb_cma_free_frozen_folio()` releases a CMA-backed frozen folio.
- `hugetlb_cma_alloc_bootmem()` reserves boot-time CMA memory for an hstate and tags `struct huge_bootmem_page` with `HUGE_BOOTMEM_CMA`.
- `hugetlb_cma_reserve()` validates sizes and declares contiguous CMA regions.
- `hugetlb_cma_exclusive_alloc()`, `hugetlb_cma_total_size()`, `hugetlb_cma_validate_params()`, and `hugetlb_early_cma()` expose policy to the core.

## Control flow
`hugetlb_cma=` accepts either one global size or comma-separated `node:size` entries, accumulating the requested CMA size. `hugetlb_cma_only=` parses a boolean. During early reservation, the code checks that the architecture reports a valid HugeTLB CMA order, rejects invalid nodes or too-small areas, derives per-node sizes for global requests, and calls `cma_declare_contiguous_multi()` with an alignment/order suitable for HugeTLB demotion. Runtime allocation first tries the preferred node, then allowed fallback nodes, sets the folio's hugetlb CMA flag, and returns the frozen folio to the core allocator.

## Dependencies
The file depends on CMA APIs, arch hooks `arch_hugetlb_cma_order()` and `arch_has_huge_bootmem_alloc()`, HugeTLB hstate helpers, node masks from `hugetlb_bootmem_set_nodes()`, bootmem node state, `memparse()`, early parameters, and frozen compound page allocation/release helpers.

## Integration points
`hugetlb.c` calls `hugetlb_cma_alloc_frozen_folio()` before contiguous allocation for gigantic runtime pages, calls `hugetlb_cma_alloc_bootmem()` when early CMA should supply gigantic boot pages, checks `hugetlb_cma_exclusive_alloc()` before falling back, uses `hugetlb_cma_total_size()` to adjust boot allocation/demotion behavior, and returns CMA pages through `hugetlb_cma_free_frozen_folio()`.

## Risks
Invalid or undersized node-specific reservations silently reduce the total CMA target after warnings. If no CMA regions are successfully declared, `hugetlb_cma_size` is reset to zero so later paths do not assume CMA availability. `hugetlb_cma_only` can disable non-CMA fallback and therefore make allocation fail even when contiguous allocation might work. Boot-time CMA is avoided when the architecture has its own bootmem allocator, so behavior is architecture-dependent.

## Test/build signals
Build coverage depends on `CONFIG_CMA` and architecture HugeTLB CMA support. Runtime signals include boot parameter parsing for global and per-node `hugetlb_cma=`, warnings for unsupported order or invalid nodes, `hugetlb_cma: reserved ...` logs, successful allocation of gigantic pages from CMA, correct release through `cma_release_frozen()`, and behavior changes when `hugetlb_cma_only` is true.
