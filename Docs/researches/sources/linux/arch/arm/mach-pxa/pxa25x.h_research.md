# Research: sources/linux/arch/arm/mach-pxa/pxa25x.h

## Purpose
- Declaration header for `pxa25x.h`. It mostly carries macros, register definitions, or cross-file prototypes that other legacy PXA/Orion setup code consumes.

## Important APIs/Data Structures
- The file is mostly declarative; the important surface is its macro set and the exported declarations that other machine files compile against.

## Control Flow
- This header has no runtime control flow of its own. Its effect is indirect: including translation units use these macros and prototypes to decide register layout, pin setup, IRQ numbering, or restart/PM behavior.

## Dependencies
- Local dependencies visible in this file are `addr-map.h`, `pxa2xx-regs.h`, `mfp-pxa25x.h`, `irqs.h`.
- External dependencies are mostly Linux core headers for `addr-map.h`, `pxa2xx-regs.h`, `mfp-pxa25x.h`, `irqs.h`.

## Integration Points
- The integration surface is primarily compile-time: other machine sources include this file's declarations and macros to stay in sync.

## Risks
- Header drift is a real risk: a stale macro or prototype silently propagates wrong register offsets or ABI expectations into every consumer at compile time.

## Test/Build Signals
- This file mostly contributes compile-time definitions, so the main signal is clean compilation by the architecture build that includes it.
