# Research: sources/linux/arch/arm/include/asm/edac.h

## Purpose
ECC atomic, DMA, SMP and interrupt safe scrub function. ECC scrubbing.  It reads memory and then writes back the original

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `edac_atomic_scrub`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `ASM_EDAC_H`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `edac_atomic_scrub` mostly compute simple values inline or forward work to out-of-line implementations.
- Inline loop or retry logic is present, so correctness depends on the surrounding synchronization rules and on hardware state eventually changing as expected.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `edac_atomic_scrub`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `ASM_EDAC_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
