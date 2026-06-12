# Research: sources/linux/arch/powerpc/mm/book3s64/slice.c

## Purpose
Implements the Book3S64 hash-MMU “slice” allocator, which tracks page-size assignments for coarse virtual-address slices and uses that information to place mappings and switch slices between base and hugepage-compatible sizes.

## Important APIs and Data Structures
- Core public entry points are `slice_get_unmapped_area()`, `arch_get_unmapped_area()`, `arch_get_unmapped_area_topdown()`, `get_slice_psize()`, `slice_init_new_context_exec()`, `slice_set_range_psize()`, `slice_is_hugepage_only_range()`, and `vma_mmu_pagesize()`.
- `struct slice_mask` represents low and high slice availability. MM context stores low/high slice size arrays plus per-page-size cached masks.
- Helpers like `slice_convert()`, `slice_find_area_*()`, and `slice_mask_for_free()` drive slice-size conversion and address selection.

## Control Flow
Address allocation begins by deciding the requested MMU page size, building a “good” mask of already-compatible slices, and trying fixed, hinted, or free placement in that mask. If needed, it expands to free slices or compatible 4K slices, allocates extended context if the address crosses limits, then converts the chosen slice set and flushes segments on all CPUs when larger page sizes are introduced.

Exec setup initializes all slices to the default page size and resets the address limit. Query helpers later read the packed low/high slice-size arrays to determine the page size for faults, SLB setup, and hugetlb checks.

## Dependencies
Relies on MM context layout from `<asm/mmu_context.h>`, page-size metadata from `<asm/mmu.h>`, hugetlb helpers, VMA iteration, security hooks, and SMP `on_each_cpu()` segment flushes. Slice conversion also integrates with SPU SLB flush support when `CONFIG_SPU_BASE` is enabled.

## Integration Points
This is the hash-MMU-specific `get_unmapped_area` backend for ordinary mmap and hugetlb mappings on ppc64. It feeds `get_slice_psize()` into SLB setup and coprocessor SLB calculation, and enforces page-size consistency rules used by hugepage-only ranges.

## Risks
The allocator mixes address-space policy with page-size conversion, so incorrect mask construction can silently place mappings into incompatible slices. Concurrency during slice conversion is guarded by `slice_convert_lock`, but stale segment state still requires explicit SLB flushes across CPUs.

## Test and Build Signals
The file exports several symbols to the wider MM subsystem and contains optional `DEBUG` tracing helpers. Key runtime branches depend on `radix_enabled()`, `CONFIG_HUGETLB_PAGE`, `CONFIG_PPC_64K_PAGES`, and whether the task is 32-bit.
