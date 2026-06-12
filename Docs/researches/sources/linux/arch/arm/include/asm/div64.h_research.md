# Research: sources/linux/arch/arm/include/asm/div64.h

## Purpose
Defines ARM-specific constants, types, and helper interfaces for div64.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `__div64_32`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASM_ARM_DIV64`, `__div64_32`, `do_div`, `__arch_xprod_64`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_AEABI`, `CONFIG_CC_OPTIMIZE_FOR_PERFORMANCE`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `__div64_32` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `linux/types.h`, `asm/compiler.h`, `asm-generic/div64.h`.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_AEABI`, `CONFIG_CC_OPTIMIZE_FOR_PERFORMANCE`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `__div64_32`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `__ASM_ARM_DIV64` is the first inclusion-sanity signal for the file.
- Compile-time or debug-oriented safety markers present here include `__always_inline`.
- There are 2 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
