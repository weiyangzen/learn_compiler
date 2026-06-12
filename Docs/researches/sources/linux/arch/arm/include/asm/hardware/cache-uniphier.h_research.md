# Research: sources/linux/arch/arm/include/asm/hardware/cache-uniphier.h

## Purpose
Provides ARM-specific register definitions, bit masks, and helper declarations for the `cache-uniphier.h` hardware block.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `uniphier_cache_init`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__CACHE_UNIPHIER_H`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_CACHE_UNIPHIER`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `uniphier_cache_init` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `linux/errno.h`.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_CACHE_UNIPHIER`.

## Integration Points
- Integration is hardware-facing: SoC support code and low-level drivers map these bit definitions onto MMIO registers or cache-controller programming sequences.
- Key integration hooks visible in this file are `uniphier_cache_init`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The contract is tightly coupled to hardware-defined bit layouts, so stale constants or mismatched register programming can fail silently.

## Test/Build Signals
- Header guard `__CACHE_UNIPHIER_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 1 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
