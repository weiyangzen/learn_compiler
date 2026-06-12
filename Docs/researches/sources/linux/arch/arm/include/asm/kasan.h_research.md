# Research: sources/linux/arch/arm/include/asm/kasan.h

## Purpose
Defines ARM-specific constants, types, and helper interfaces for kasan.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `kasan_early_init`, `kasan_init`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASM_KASAN_H`, `KASAN_SHADOW_SCALE_SHIFT`.
- Extern symbols referenced or declared here include `kasan_init`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_KASAN`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `kasan_early_init`, `kasan_init` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `asm/kasan_def.h`.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_KASAN`.

## Integration Points
- Integration sits in the ARM memory-management pipeline, from early page-table construction through runtime mapping, fault, and cache-maintenance paths.
- Key integration hooks visible in this file are `kasan_init`, `kasan_early_init`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `__ASM_KASAN_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 1 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
