# Research: sources/linux/arch/arm64/kvm/hyp/include/nvhe/gfp.h

## Purpose
This header declares the nVHE hypervisor page allocator interface and the hyp memory-pool structure that tracks free pages by order.

## Important APIs/Data Structures
- `struct hyp_pool` contains a spinlock, free lists per order, pool address range, and maximum order.
- Declares `hyp_alloc_pages()`, `hyp_split_page()`, `hyp_get_page()`, `hyp_put_page()`, and `hyp_pool_init()`.
- `HYP_NO_ORDER` is the sentinel order value.

## Control Flow
- The intended model is buddy-style page allocation with explicit refcount manipulation and no freeing of pages already in active use.

## Dependencies
- Depends on `nvhe/memory.h` for `struct hyp_page` and `nvhe/spinlock.h` for the EL2 spinlock type.

## Integration Points
- pKVM memory management and per-VM stage-2 page-table allocation use this allocator through `struct hyp_pool`.

## Risks
- Allocation correctness depends on callers honoring locking and page-refcount discipline.
- The header documents that used pages cannot be freed, reflecting a constrained allocator contract.

## Test/Build Signals
- Build signal is straightforward.
- Functional validation is indirect through pKVM memory-protection and stage-2 allocation paths.
