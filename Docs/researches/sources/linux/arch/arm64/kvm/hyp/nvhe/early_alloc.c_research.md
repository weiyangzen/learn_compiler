# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/early_alloc.c

## Purpose
This file implements the simple bootstrap allocator used by nVHE EL2 before the normal hyp allocator and page metadata are fully available.

## Important APIs/Data Structures
- Global `hyp_early_alloc_mm_ops` exposes allocator callbacks to generic pgtable code.
- State is tracked through static `base`, `end`, and `cur` pointers plus exported `hyp_physvirt_offset`.
- Public functions are `hyp_early_alloc_nr_used_pages()`, `hyp_early_alloc_contig()`, `hyp_early_alloc_page()`, and `hyp_early_alloc_init()`.

## Control Flow
- `hyp_early_alloc_init()` seeds the allocator from a contiguous virtual range and populates `hyp_early_alloc_mm_ops` with alloc and phys/virt translation callbacks.
- `hyp_early_alloc_contig()` bounds-checks the request, bumps `cur`, zeroes the allocation, and returns it.
- `hyp_early_alloc_page()` is a one-page wrapper around the contiguous allocator.

## Dependencies
- Uses generic pgtable allocator callback types and phys/virt conversion helpers from `nvhe/memory.h`.

## Integration Points
- Early page-table setup can pass `hyp_early_alloc_mm_ops` into KVM pgtable constructors before `hyp_pool` is ready.

## Risks
- This allocator never frees memory and assumes single-threaded early-boot use.
- Out-of-range allocation fails by returning `NULL`; callers must handle exhaustion explicitly.

## Test/Build Signals
- The implementation is small and deterministic.
- Real validation comes from successful early hyp initialization and page-table construction.
