# Research: sources/linux/arch/sparc/mm/tsb.c

## Purpose
Manages SPARC64 Translation Storage Buffers: hashing, flushing, per-mm TSB allocation and growth, and TSB-backed MMU context lifetime.

## Important APIs/Data Structures
- Core helpers: `flush_tsb_kernel_range()`, `flush_tsb_user()`, `flush_tsb_user_page()`, `pgtable_cache_init()`, `tsb_grow()`, `init_new_context()`, and `destroy_context()`.
- Important data: `swapper_tsb`, per-mm `context.tsb_block[]`, `pgtable_cache`, and the `tsb_caches[]` slab caches.

## Control Flow
- Flush paths compute TSB hashes and invalidate either one entry, a batched set, or a scanned kernel range depending on size and page class.
- `tsb_grow()` picks a larger cache based on RSS, allocates a physically aligned TSB, copies old entries when present, commits it under `mm->context.lock`, and synchronizes other CPUs afterward.
- Context initialization provisions base and optional hugepage TSBs, while destruction frees TSB storage and any ADI tag state.

## Dependencies
- Depends on TLB type information, hypervisor versus physical-address rules, slab allocators, and PROM reporting for fatal allocation failures.
- Integrates with MMU context bookkeeping in `asm/mmu_context.h`.

## Integration Points
- Works directly with `tlb.c`, SPARC64 fault handling, and context-switch code that programs TSB registers for a running `mm_struct`.

## Risks
- The commit path deliberately allows lock-protected TSB replacement while other CPUs may still fill the old TSB; the ordering assumptions are subtle.
- High-order allocation fallback and hugepage bookkeeping mean memory-pressure behavior can differ sharply from steady-state behavior.

## Test/Build Signals
- Build signals include successful linkage against `copy_tsb()` and low-level TSB flush helpers.
- Runtime signals are stable TSB growth under RSS pressure and correct context teardown without leaked tag storage.
