# Research: sources/linux/include/asm-generic/cacheflush.h

## Purpose
Provides no-op or memcpy-based cache maintenance defaults for systems where the architecture does not need explicit cache flushing.

## Important APIs/Data Structures
- Inline functions: `flush_cache_all`, `flush_cache_mm`, `flush_cache_dup_mm`, `flush_cache_range`, `flush_cache_page`, `flush_dcache_page`, `flush_dcache_mmap_lock`, `flush_dcache_mmap_unlock`, `flush_icache_range`, `flush_icache_user_page`, `flush_cache_vmap`, `flush_cache_vmap_early`, `flush_cache_vunmap`.
- Macros and aliases: `ARCH_IMPLEMENTS_FLUSH_DCACHE_PAGE`, `flush_icache_user_range`, `copy_to_user_page(vma, page, vaddr, dst, src, len)`, `copy_from_user_page(vma, page, vaddr, dst, src, len)`.
- Data declarations: struct `mm_struct`, struct `vm_area_struct`, struct `page`, struct `address_space`, struct `page`.

## Control Flow
Callers enter through the inline helpers (`flush_cache_all()`, `flush_cache_mm()`, `flush_cache_dup_mm()`, `flush_cache_range()`, `flush_cache_page()`, `flush_dcache_page()`, `flush_dcache_mmap_lock()`, `flush_dcache_mmap_unlock()`...); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Architecture-provided symbols can short-circuit defaults through guards such as `ARCH_IMPLEMENTS_FLUSH_DCACHE_PAGE`, `copy_from_user_page`, `copy_to_user_page`, `flush_cache_all`, `flush_cache_dup_mm`, `flush_cache_mm`, `flush_cache_page`, `flush_cache_range`. User-memory paths are fault-aware and return kernel errno values instead of assuming the access succeeds.

## Dependencies
- Includes: `<linux/instrumented.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It integrates with the memory-management core and architecture page-table code, so compile-time configuration selects much of the behavior. Integration is mainly through macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.
- MM and page-table fallbacks are highly configuration-sensitive; an apparently no-op helper may be correct only for cache-coherent or folded-page-table architectures.
- ABI and user-access helpers must preserve type width, sign extension, and fault-return behavior for both native and compat tasks.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
