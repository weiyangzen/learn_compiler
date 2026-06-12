# Research: sources/linux/mm/hugetlb_cma.h

## Purpose
`hugetlb_cma.h` is the internal interface between the HugeTLB core and CMA-backed HugeTLB support. It exposes CMA allocation, free, boot reservation, policy, and validation functions when `CONFIG_CMA` is enabled, and provides inert stubs otherwise.

## Important APIs/data structures
- `hugetlb_cma_free_frozen_folio()` releases a CMA-backed frozen hugetlb folio.
- `hugetlb_cma_alloc_frozen_folio()` allocates a frozen folio for an order, GFP mask, preferred node, and allowed nodemask.
- `hugetlb_cma_alloc_bootmem()` reserves boot-time CMA memory for an hstate and may update the selected node.
- `hugetlb_cma_exclusive_alloc()` reports whether non-CMA fallback should be skipped.
- `hugetlb_cma_total_size()` reports total reserved HugeTLB CMA size.
- `hugetlb_cma_validate_params()` normalizes parsed CMA policy after hugetlb command-line parsing.
- `hugetlb_early_cma()` reports whether a given hstate should be allocated from early CMA.

## Control flow
Consumers include this header and call the same API regardless of configuration. With `CONFIG_CMA`, the calls resolve to `hugetlb_cma.c`. Without it, allocation calls return `NULL`, size returns zero, exclusive allocation returns false, validation does nothing, and early CMA is disabled.

## Dependencies
The enabled declarations depend on `struct folio`, `struct hstate`, `struct huge_bootmem_page`, `gfp_t`, and `nodemask_t` definitions supplied by included HugeTLB/mm headers in callers. The disabled stubs avoid linking any CMA implementation.

## Integration points
`hugetlb.c` uses this header for gigantic runtime allocation, bootmem allocation, CMA-only fallback policy, boot allocation gating, and freeing CMA-backed folios. `hugetlb_cma.c` supplies the enabled implementation.

## Risks
The stubbed configuration changes behavior by making all CMA paths unavailable while still allowing the core to compile. Callers must treat `NULL` allocation returns and zero total size as normal. The header intentionally hides CMA details, so misuse is mostly from assuming CMA was enabled or available after a stub return.

## Test/build signals
Build signals are `CONFIG_CMA=y` versus disabled builds. Runtime signals appear only in enabled builds through HugeTLB CMA boot logs and successful gigantic allocations. Disabled builds should continue to allocate via non-CMA HugeTLB paths and should not reference CMA symbols.
