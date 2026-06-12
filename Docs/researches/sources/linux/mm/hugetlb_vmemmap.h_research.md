# Research: sources/linux/mm/hugetlb_vmemmap.h

## Purpose
`hugetlb_vmemmap.h` is the private HugeTLB Vmemmap Optimization interface used by HugeTLB and sparsemem code. It defines the reserved vmemmap metadata size, declares the optimize/restore entry points, and supplies no-op fallbacks when HVO is not compiled in.

## Important APIs and Data Structures
The main constants are `HUGETLB_VMEMMAP_RESERVE_SIZE`, fixed to one base page, and `HUGETLB_VMEMMAP_RESERVE_PAGES`, expressed in `struct page` units. When `CONFIG_HUGETLB_PAGE_OPTIMIZE_VMEMMAP` is enabled, the header declares `hugetlb_vmemmap_restore_folio()`, `hugetlb_vmemmap_restore_folios()`, `hugetlb_vmemmap_optimize_folio()`, `hugetlb_vmemmap_optimize_folios()`, and `hugetlb_vmemmap_optimize_bootmem_folios()`. With `CONFIG_SPARSEMEM_VMEMMAP_PREINIT`, it also declares `hugetlb_vmemmap_init_early()` and `hugetlb_vmemmap_init_late()`.

## Control Flow
Callers use `hugetlb_vmemmap_optimizable()` to test whether an `hstate` has enough vmemmap space to deduplicate. That helper delegates to `hugetlb_vmemmap_optimizable_size()`, which subtracts the reserved metadata page from the total vmemmap size and returns zero if `sizeof(struct page)` is not a power of two. In non-HVO builds, restore and optimize calls are inlined to no-ops, while batched restore moves all folios from the input list to the non-HVO output list.

## Dependencies
The header includes `linux/hugetlb.h`, `linux/io.h`, and `linux/memblock.h` for `hstate`, `folio`, list, I/O, and boot memory types used in prototypes. Its implementation is provided by `hugetlb_vmemmap.c`.

## Integration Points
HugeTLB allocation/free paths can include this header unconditionally because it hides Kconfig differences behind static inline stubs. Sparsemem boot code can call `hugetlb_vmemmap_init_early()` and `hugetlb_vmemmap_init_late()` without carrying separate compile-time behavior when HVO is unavailable.

## Risks
The reserve-size contract is central: implementation code assumes one vmemmap page is enough to hold every `struct page` subpage that remains genuinely distinct. A future growth in used subpage metadata would require coordinated changes here and in the implementation's compile-time checks. The power-of-two `struct page` guard also means HVO silently becomes non-optimizable on incompatible layouts.

## Test and Build Signals
Build behavior is mostly Kconfig driven. `CONFIG_HUGETLB_PAGE_OPTIMIZE_VMEMMAP=n` should compile callers against the stubs and produce no optimization side effects. `CONFIG_SPARSEMEM_VMEMMAP_PREINIT=y` adds early/late boot prototypes. Runtime observability comes indirectly from HugeTLB HVO behavior and the sysctl registered by the C file.
