# Research: sources/linux/arch/xtensa/include/asm/highmem.h

## Purpose
Defines Xtensa highmem mapping helpers and per-page temporary mapping interfaces.

## Important APIs/Data Structures
- Extern/prototype interfaces visible here include `DCACHE_ALIAS`, `kmap_local_map_idx`, `kmap_local_unmap_idx`, `flush_cache_all`, `kmap_init`.
- Important data structures mentioned here include `struct page`.
- Important macros/constants include `_XTENSA_HIGHMEM_H`, `PKMAP_BASE`, `LAST_PKMAP`, `LAST_PKMAP_MASK`, `PKMAP_NR`, `PKMAP_ADDR`, `kmap_prot`, `get_pkmap_color`.

## Control Flow
- The file is mostly declarative, so its effective control flow comes from the code or tooling that consumes these definitions.
- The implementation also relies on macro-style helpers such as `PKMAP_BASE`, `LAST_PKMAP`, `LAST_PKMAP_MASK`, `PKMAP_NR`, `PKMAP_ADDR`, `DCACHE_ALIAS`, which indicates interaction with common low-level infrastructure.

## Dependencies
- Direct header dependencies: `linux/wait.h`, `linux/pgtable.h`, `asm/cacheflush.h`, `asm/fixmap.h`.
- Compile-time dependencies are gated by configuration symbols including `CONFIG_HIGHMEM`.

## Integration Points
- Architecture integration is visible through `asm/` headers, which bind this file to low-level ABI contracts such as page tables, traps, atomics, cache handling, or boot entry rules.

## Risks
- Memory-management and cache/TLB coordination are a risk area because stale translations or incomplete maintenance can produce subtle failures.
- Configuration mistakes can silently exclude required code paths or combine incompatible options, so some integration risk sits in selection logic rather than runtime code.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `linux/wait.h`, `linux/pgtable.h`, `asm/cacheflush.h`, `asm/fixmap.h`.
- Compile-time behavior is steered by local macros such as `_XTENSA_HIGHMEM_H`, `PKMAP_BASE`, `LAST_PKMAP`, `LAST_PKMAP_MASK`, `PKMAP_NR`.
- Configuration sensitivity is visible through `CONFIG_HIGHMEM`.
