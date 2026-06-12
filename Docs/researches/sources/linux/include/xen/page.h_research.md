# Research: sources/linux/include/xen/page.h

## Purpose
`page.h` provides Linux-side Xen page-size constants, PFN conversion helpers, and declarations for extra/released Xen memory accounting.

## Important APIs/data structures
- `XEN_PAGE_SHIFT`, `XEN_PAGE_SIZE`, and `XEN_PAGE_MASK` define the 4 KiB Xen hypercall page granularity.
- `xen_offset_in_page()`, `XEN_PFN_DOWN()`, and `XEN_PFN_UP()` perform Xen-page arithmetic.
- `xen_pfn_to_page()` and `page_to_xen_pfn()` bridge Linux `struct page` PFNs and Xen PFNs when host `PAGE_SIZE` may be larger.
- `XEN_PFN_PER_PAGE` records the ratio between Linux pages and Xen pages.
- `struct xen_memory_region`, `xen_extra_mem`, and `xen_released_pages` describe Xen memory regions managed during boot/ballooning.

## Control flow
This header is mostly inline conversion logic. Callers translate pages to Xen PFNs before hypercalls or grant operations, and translate Xen PFNs back to Linux pages when Xen reports frame numbers.

## Dependencies
It includes `asm/page.h` and `asm/xen/page.h` for architecture-specific PFN/GFN translation such as `pfn_to_gfn()`.

## Integration points
Memory reservation, grant-table, balloon, SWIOTLB, and Xen boot memory code all use these helpers to keep Linux page accounting aligned with Xen's fixed 4 KiB ABI.

## Risks
The file assumes `PAGE_SIZE` is a multiple of `XEN_PAGE_SIZE`; architectures violating that would break conversions. Confusing Xen PFNs with Linux PFNs or GFNs can corrupt mappings.

## Test/build signals
Build coverage comes from most Xen memory code. Runtime signals include correct page/frame conversion on systems with larger base pages and sane accounting in `xen_extra_mem` and `xen_released_pages`.
