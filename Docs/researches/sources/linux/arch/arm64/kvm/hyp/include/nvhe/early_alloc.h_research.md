# Research: sources/linux/arch/arm64/kvm/hyp/include/nvhe/early_alloc.h

## Purpose
This header declares the early boot-time page allocator used by nVHE hyp code before the normal hyp page allocator is available.

## Important APIs/Data Structures
- Declares `hyp_early_alloc_init()`, `hyp_early_alloc_nr_used_pages()`, `hyp_early_alloc_page()`, `hyp_early_alloc_contig()`, and exported `hyp_early_alloc_mm_ops`.

## Control Flow
- The API supports initialization from a contiguous memory window, one-page allocation, contiguous multi-page allocation, and reporting how much of the bootstrap pool has been consumed.

## Dependencies
- Uses `struct kvm_pgtable_mm_ops` from `asm/kvm_pgtable.h`.

## Integration Points
- `nvhe/early_alloc.c` provides the implementation.
- Early page-table and bootstrap setup code can pass `hyp_early_alloc_mm_ops` into generic pgtable helpers.

## Risks
- The API has no free path and is only appropriate before full allocator setup.

## Test/Build Signals
- Build signal is straightforward linkage.
- Runtime confidence depends on successful early page-table construction during hyp initialization.
