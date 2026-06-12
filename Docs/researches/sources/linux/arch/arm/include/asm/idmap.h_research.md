# Research: sources/linux/arch/arm/include/asm/idmap.h

## Purpose
Tag a function as requiring to be executed via an identity mapping.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `setup_mm_for_reboot`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASM_IDMAP_H`, `__idmap`.
- Extern symbols referenced or declared here include `idmap_pgd`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `setup_mm_for_reboot` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `linux/compiler.h`, `linux/pgtable.h`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `idmap_pgd`, `setup_mm_for_reboot`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Address-space interpretation is sensitive here; mixing physical, virtual, DMA, or MMIO addresses incorrectly would produce subtle breakage.

## Test/Build Signals
- Header guard `__ASM_IDMAP_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
