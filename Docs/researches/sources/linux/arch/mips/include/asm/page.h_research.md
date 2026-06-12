# Research: sources/linux/arch/mips/include/asm/page.h

## Purpose
`page.h` is the MIPS architecture page/memory-layout header. It defines page-size derivation for FTLB/VTLB modes, huge-page constants, typed page-table wrappers, physical/virtual translation helpers, and architecture-specific page clearing/copying hooks.

## Important APIs/data structures
- `page_size_ftlb()` converts `Conf4.mmuextdef` and `PAGE_SIZE` into the hardware page-size encoding.
- Huge-page constants `HPAGE_SHIFT`, `HPAGE_SIZE`, `HPAGE_MASK`, and `HUGETLB_PAGE_ORDER` depend on `CONFIG_MIPS_HUGE_TLB_SUPPORT`.
- Page operations: `build_clear_page()`, `build_copy_page()`, `clear_page()`, `copy_page()`, `clear_user_page()`, and `copy_user_highpage()`.
- Typed MMU wrappers: `pte_t`, `pgd_t`, `pgprot_t`, and `pgtable_t`, with 32-bit vs 64-bit physical-address variants.
- Translation helpers: `___pa()`, `__pa()`, `__va()`, `__pa_symbol()`, `pfn_to_kaddr()`, `virt_to_pfn()`, `virt_to_page()`, `virt_addr_valid()`.
- Misc support: `pages_do_alias()`, `ptep_buddy()`, and `kaslr_offset()`.

## Control flow
- `page_size_ftlb()` branches on MMU extension type and page size, falling back to `panic()` for invalid combinations.
- `clear_user_page()` clears the target page and conditionally flushes cache if aliasing is detected by `pages_do_alias()`.
- `___pa()` has three translation paths: 64-bit segment decode, legacy MIPS32 masking, or EVA offset arithmetic.
- `virt_addr_valid()` delegates to `__virt_addr_valid()`, keeping the policy out of the header.

## Dependencies
- Includes MIPS register and address-space headers (`spaces.h`, `asm/mipsregs.h`) plus generic Linux PFN helpers and memory-model support.
- Depends on external cache/TLB/page-copy implementations supplied elsewhere in the architecture code.

## Integration points
- Core dependency for MIPS memory management, page allocator code, highmem/user page copying, and any subsystem that needs physical/virtual conversions during early boot or runtime.
- The page-table wrapper types shape many other MM and TLB interfaces.

## Risks
- Address translation behavior depends on build options such as `CONFIG_64BIT` and `CONFIG_EVA`; code that assumes one map can fail on another.
- Huge-page macros intentionally build-bug when unsupported, so generic code must guard them correctly.
- `__pa()`/`__va()` are documented as mem-init helpers, not universally safe conversions.

## Test/build signals
- This is an architecture-critical header that is exercised by almost any MIPS kernel build.
- No kernel build or MM test was run as part of this task, so the signals here are source inspection only.
