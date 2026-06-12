# Research: sources/linux/arch/arm64/mm/pgd.c

## Purpose
This file implements top-level page-directory allocation for ARM64 user address spaces. It decides whether a PGD can be allocated as a single page or requires an architecture-aligned slab object and wires up the initialization of that cache.

## Important APIs/Data Structures
- `pgdir_is_page_size()` determines whether the effective PGD size collapses to one page under the active page-table level configuration.
- `pgd_alloc()` and `pgd_free()` provide the architecture PGD allocator/free pair.
- `pgtable_cache_init()` creates `pgd_cache` when top-level directories need special alignment or size.
- Static state: `pgd_cache`.

## Control Flow
- Boot-time `pgtable_cache_init()` returns immediately if the top-level directory is page-sized.
- Otherwise it validates 52-bit PA alignment assumptions and creates a slab cache sized and aligned to `PGD_SIZE`.
- Runtime `pgd_alloc()` chooses between `__pgd_alloc()` and `kmem_cache_alloc(pgd_cache, GFP_PGTABLE_USER)`.
- `pgd_free()` mirrors the same decision when releasing the object.

## Dependencies
- Generic MM, GFP, highmem, slab APIs.
- ARM64 page-table helpers from `<asm/pgalloc.h>`, `<asm/page.h>`, and `<asm/tlbflush.h>`.
- Runtime level-selection helpers such as `pgtable_l4_enabled()` and `pgtable_l5_enabled()`.

## Integration Points
- This file is the architecture endpoint used whenever a new `mm_struct` needs a PGD.
- The `pgd_cache` path supports configurations where architectural alignment exceeds a base page.
- It complements lower-level page-table allocators implemented elsewhere in the ARM64 MM stack.

## Risks
- Effective PGD size depends on runtime page-table-level enablement, not only compile-time constants, so allocator selection must stay in sync with hardware/runtime layout.
- The special cache path is easy to forget when changing top-level layout or 52-bit physical-address requirements.

## Test/Build Signals
- `BUILD_BUG_ON(!IS_ALIGNED(PGD_SIZE, 64))` protects the PA52 alignment rule.
- `SLAB_PANIC` on cache creation makes failures fatal and immediately visible at boot.
- There are no initcalls in this file; integration is exercised implicitly through process address-space creation.
