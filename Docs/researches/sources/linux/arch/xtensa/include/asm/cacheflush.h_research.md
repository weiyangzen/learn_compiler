# Research: sources/linux/arch/xtensa/include/asm/cacheflush.h

## Purpose
Declares and inlines Xtensa cache flush/invalidate APIs used by memory-management and executable mapping code.

## Important APIs/Data Structures
- Extern/prototype interfaces visible here include `__invalidate_dcache_all`, `__invalidate_icache_all`, `__invalidate_dcache_page`, `__invalidate_icache_page`, `__invalidate_icache_range`, `__invalidate_dcache_range`, `__flush_invalidate_dcache_all`, `__flush_dcache_page`.
- Important data structures mentioned here include `struct vm_area_struct`, `struct folio`, `struct page`.
- Important macros/constants include `_XTENSA_CACHEFLUSH_H`, `__flush_invalidate_dcache_all`, `__flush_invalidate_dcache_page`, `__flush_invalidate_dcache_range`, `flush_cache_all`, `flush_cache_range`, `flush_icache_range`, `flush_cache_page`.

## Control Flow
- The file is mostly declarative, so its effective control flow comes from the code or tooling that consumes these definitions.

## Dependencies
- Direct header dependencies: `linux/mm.h`, `asm/processor.h`, `asm/page.h`, `asm-generic/cacheflush.h`.
- Compile-time dependencies are gated by configuration symbols including `CONFIG_MMU`, `CONFIG_SMP`.

## Integration Points
- Architecture integration is visible through `asm/` headers, which bind this file to low-level ABI contracts such as page tables, traps, atomics, cache handling, or boot entry rules.

## Risks
- Memory-management and cache/TLB coordination are a risk area because stale translations or incomplete maintenance can produce subtle failures.
- Configuration mistakes can silently exclude required code paths or combine incompatible options, so some integration risk sits in selection logic rather than runtime code.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `linux/mm.h`, `asm/processor.h`, `asm/page.h`, `asm-generic/cacheflush.h`.
- Compile-time behavior is steered by local macros such as `_XTENSA_CACHEFLUSH_H`, `__flush_invalidate_dcache_all`, `__flush_invalidate_dcache_page`, `__flush_invalidate_dcache_range`, `flush_cache_all`.
- Configuration sensitivity is visible through `CONFIG_MMU`, `CONFIG_SMP`.
