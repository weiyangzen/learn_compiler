# Research: sources/linux/arch/arm/mach-pxa/addr-map.h

## Purpose
- Declaration header for `addr-map.h`. It mostly carries macros, register definitions, or cross-file prototypes that other legacy PXA/Orion setup code consumes.

## Important APIs/Data Structures
- Prominent symbols in this file include `PXA_CS0_PHYS`, `PXA_CS1_PHYS`, `PXA_CS2_PHYS`, `PXA_CS3_PHYS`, `PXA_CS4_PHYS`, `PXA_CS5_PHYS`, `PXA300_CS0_PHYS`, `PXA300_CS1_PHYS`, `PXA3xx_CS2_PHYS`, `PXA3xx_CS3_PHYS`.

## Control Flow
- This header has no runtime control flow of its own. Its effect is indirect: including translation units use these macros and prototypes to decide register layout, pin setup, IRQ numbering, or restart/PM behavior.

## Dependencies
- The file has no meaningful local include graph beyond the standard kernel build environment.

## Integration Points
- The integration surface is primarily compile-time: other machine sources include this file's declarations and macros to stay in sync.

## Risks
- The file is tightly coupled to fixed MMIO addresses and register bit layouts. Any silicon variant mismatch or stale register definition can fail very early and usually without graceful recovery.
- Header drift is a real risk: a stale macro or prototype silently propagates wrong register offsets or ABI expectations into every consumer at compile time.

## Test/Build Signals
- This file mostly contributes compile-time definitions, so the main signal is clean compilation by the architecture build that includes it.
