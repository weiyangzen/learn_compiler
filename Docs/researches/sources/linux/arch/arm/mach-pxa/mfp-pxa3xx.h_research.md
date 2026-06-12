# Research: sources/linux/arch/arm/mach-pxa/mfp-pxa3xx.h

## Purpose
- PXA3xx-oriented MFP convenience header. It exposes the MFPR base, the plain GPIO aliases, and tiny wrappers around the shared `linux/soc/pxa` MFP library.

## Important APIs/Data Structures
- Prominent symbols in this file include `pxa3xx_mfp_write`, `pxa3xx_mfp_config`, `MFPR_BASE`, `GPIO0_GPIO`, `GPIO1_GPIO`, `GPIO2_GPIO`, `GPIO3_GPIO`, `GPIO4_GPIO`, `GPIO5_GPIO`, `GPIO6_GPIO`.
- The MFP headers encode pin muxing and low-power behavior as packed configuration words rather than imperative code, so board files pass arrays of descriptors into generic helpers.

## Control Flow
- This header has no runtime control flow of its own. Its effect is indirect: including translation units use these macros and prototypes to decide register layout, pin setup, IRQ numbering, or restart/PM behavior.

## Dependencies
- External dependencies are mostly Linux core headers for `linux/soc/pxa/mfp.h`.

## Integration Points
- The integration surface is primarily compile-time: other machine sources include this file's declarations and macros to stay in sync.

## Risks
- Header drift is a real risk: a stale macro or prototype silently propagates wrong register offsets or ABI expectations into every consumer at compile time.

## Test/Build Signals
- This file mostly contributes compile-time definitions, so the main signal is clean compilation by the architecture build that includes it.
