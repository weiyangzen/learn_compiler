# Research: sources/linux/arch/arm64/mm/copypage.c

## Purpose
This file provides higher-level page copy helpers that layer cache and MTE/KASAN metadata handling on top of the raw `copy_page` primitive.

## Important APIs/Data Structures
The exported APIs are `copy_highpage()` and `copy_user_highpage()`. Important data structures are `struct page`, `struct folio`, and page/folio MTE-tag state accessed through helpers like `page_mte_tagged()`, `folio_try_hugetlb_mte_tagging()`, and `mte_copy_page_tags()`.

## Control Flow
`copy_highpage()` first copies the page bytes, resets hardware KASAN tags if needed, then returns early when MTE is unsupported. For hugetlb folios it copies tags for every subpage only when the source hugetlb folio is tagged and the copy starts from the first page; for normal pages it conditionally re-establishes per-page tag state. `copy_user_highpage()` then flushes the destination dcache after the copy.

## Dependencies
It depends on page/folio MM APIs, cacheflush support, CPU feature checks, and MTE helpers from [`sources/linux/arch/arm64/lib/mte.S`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/mte.S). The raw page-data copy comes from [`sources/linux/arch/arm64/lib/copy_page.S`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/copy_page.S).

## Integration Points
This file is the MM-facing wrapper that keeps data bytes, cache state, KASAN state, and MTE tags coherent during page migration or COW-like copy paths.

## Risks
The most important risks are losing or spuriously creating MTE tag state, especially for hugetlb folios, and forgetting the dcache flush on user-visible pages. Metadata drift here would create hard-to-debug memory-tag faults long after the copy.

## Test/Build Signals
Signals are successful builds with and without `CONFIG_ARM64_MTE`, correct page-data copies, preserved tag state on tagged pages, and expected cache behavior for user mappings.
