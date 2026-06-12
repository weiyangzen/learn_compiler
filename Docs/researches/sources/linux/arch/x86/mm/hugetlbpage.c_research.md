# Research: sources/linux/arch/x86/mm/hugetlbpage.c

## Purpose
Provides x86-specific hugetlb capability checks used to decide which huge page sizes are legal and which gigantic-page CMA order should be exposed.

## Important APIs/data structures
- `arch_hugetlb_valid_size(unsigned long size)`: x86-64 gate for supported hugetlb sizes.
- `gigantic_pages_init()`: optional `arch_initcall` that registers the PUD-sized hugetlb hstate when contiguous allocation support and 1GiB pages are available.
- `arch_hugetlb_cma_order()`: reports the CMA order required for gigantic pages.

## Control flow
On x86-64, `arch_hugetlb_valid_size()` accepts PMD-sized huge pages unconditionally and PUD-sized pages only when the CPU advertises `X86_FEATURE_GBPAGES`. If `CONFIG_CONTIG_ALLOC` is enabled, boot-time init registers the gigantic hstate under the same CPU capability condition. The CMA-order helper returns `PUD_SHIFT - PAGE_SHIFT` for 1GiB-capable systems and zero otherwise.

## Dependencies
- CPU feature detection via `boot_cpu_has(X86_FEATURE_GBPAGES)`.
- Generic hugetlb interfaces such as `hugetlb_add_hstate()`.
- Kconfig guards: `CONFIG_X86_64` and `CONFIG_CONTIG_ALLOC`.

## Integration points
- Consumed by generic hugetlb code when validating mount/sysctl/runtime huge-page sizes.
- Contributes boot-time gigantic page availability through `arch_initcall`.
- Influences CMA-backed gigantic page allocation policy.

## Risks
- Small file, but architecture policy is encoded entirely in CPU feature checks; mismatches with paging support expectations would cause user-visible hugepage availability bugs.
- The `CONFIG_CONTIG_ALLOC` path only advertises gigantic pages when runtime allocation infrastructure is available, so config drift can change behavior without source changes here.

## Test/build signals
- Build-time behavior depends almost entirely on `CONFIG_X86_64` and `CONFIG_CONTIG_ALLOC`.
- Runtime signals are whether hugetlb exposes 1GiB pages and whether CMA gigantic-page allocation is enabled on CPUs with `GBPAGES`.
