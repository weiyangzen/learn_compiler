# Research: sources/linux/arch/arm/mach-pxa/mfp-pxa27x.h

## Purpose
- Declaration header for `mfp-pxa27x.h`. It mostly carries macros, register definitions, or cross-file prototypes that other legacy PXA/Orion setup code consumes.

## Important APIs/Data Structures
- Prominent symbols in this file include `keypad_set_wake`, `GPIO3_GPIO`, `GPIO4_GPIO`, `GPIO85_GPIO`, `GPIO86_GPIO`, `GPIO87_GPIO`, `GPIO88_GPIO`, `GPIO89_GPIO`, `GPIO90_GPIO`, `GPIO91_GPIO`.
- The MFP headers encode pin muxing and low-power behavior as packed configuration words rather than imperative code, so board files pass arrays of descriptors into generic helpers.

## Control Flow
- This header has no runtime control flow of its own. Its effect is indirect: including translation units use these macros and prototypes to decide register layout, pin setup, IRQ numbering, or restart/PM behavior.

## Dependencies
- Local dependencies visible in this file are `mfp-pxa2xx.h`.
- External dependencies are mostly Linux core headers for `mfp-pxa2xx.h`.

## Integration Points
- The integration surface is primarily compile-time: other machine sources include this file's declarations and macros to stay in sync.

## Risks
- Header drift is a real risk: a stale macro or prototype silently propagates wrong register offsets or ABI expectations into every consumer at compile time.

## Test/Build Signals
- This file mostly contributes compile-time definitions, so the main signal is clean compilation by the architecture build that includes it.
