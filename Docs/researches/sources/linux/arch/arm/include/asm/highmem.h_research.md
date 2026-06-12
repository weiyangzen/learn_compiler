# Research: sources/linux/arch/arm/include/asm/highmem.h

## Purpose
Defines ARM-specific constants, types, and helper interfaces for highmem.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `kmap_high_get`, `arch_kmap_local_high_get`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `_ASM_HIGHMEM_H`, `PKMAP_BASE`, `LAST_PKMAP`, `LAST_PKMAP_MASK`, `PKMAP_NR`, `PKMAP_ADDR`, `flush_cache_kmaps`, `ARCH_NEEDS_KMAP_HIGH_GET`, and 4 more.
- Extern symbols referenced or declared here include `pkmap_page_table`, `kmap_high_get`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_SMP`, `CONFIG_CPU_TLB_V6`, `CONFIG_HIGHMEM`, `CONFIG_CPU_CACHE_VIVT`, `CONFIG_ARM_ERRATA_798181`, `CONFIG_DEBUG_HIGHMEM`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `kmap_high_get`, `arch_kmap_local_high_get` mostly compute simple values inline or forward work to out-of-line implementations.
- Inline loop or retry logic is present, so correctness depends on the surrounding synchronization rules and on hardware state eventually changing as expected.

## Dependencies
- Direct includes are `asm/cachetype.h`, `asm/fixmap.h`.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_SMP`, `CONFIG_CPU_TLB_V6`, `CONFIG_HIGHMEM`, `CONFIG_CPU_CACHE_VIVT`, `CONFIG_ARM_ERRATA_798181`, `CONFIG_DEBUG_HIGHMEM`.

## Integration Points
- Integration sits in the ARM memory-management pipeline, from early page-table construction through runtime mapping, fault, and cache-maintenance paths.
- Key integration hooks visible in this file are `pkmap_page_table`, `kmap_high_get`, `arch_kmap_local_high_get`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Multiple `CONFIG_*` forks increase the chance of stale stubs, untested branches, or architecture-specific build regressions.

## Test/Build Signals
- Header guard `_ASM_HIGHMEM_H` is the first inclusion-sanity signal for the file.
- Compile-time or debug-oriented safety markers present here include `BUG`, `#error`.
- There are 6 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
