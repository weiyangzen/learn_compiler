# Research: sources/linux/arch/mips/include/asm/mach-bcm47xx/cpu-feature-overrides.h

## Purpose
This header overrides generic MIPS CPU feature discovery for BCM47xx systems. Unlike the ATH79 and AU1x00 versions, several feature bits are conditional on whether the build targets the BCMA-backed path or the SSB-backed path.

## Important APIs/Data Structures
There are no functions or structs. The interface is the set of `cpu_has_*` capability macros and cache-line size macros, with conditional definitions for watch registers, MIPS32r2, DSP extensions, vectored interrupts, and performance counter interrupt support.

## Control Flow
Control flow is compile-time only. Generic MIPS code includes this header and emits different implementations depending on the selected feature macros. The BCMA and SSB configurations produce different CPU capability surfaces even though they belong to the same broad machine family.

## Dependencies
The header depends on configuration symbols `CONFIG_BCM47XX_BCMA` and `CONFIG_BCM47XX_SSB`. It also assumes the rest of the BCM47xx port selects exactly one backend in the common cases encoded by the `#if/#elif` blocks.

## Integration Points
It integrates with low-level cache, exception, atomic, interrupt, and DSP-aware code paths in the generic MIPS arch layer. For BCM47xx specifically, it aligns the CPU model used by core MIPS code with the bus/backend split represented in `bcm47xx.h`.

## Risks
If both or neither backend configs are enabled, some feature macros here may remain undefined because the file only handles exclusive BCMA-vs-SSB cases for several properties. That makes configuration correctness a real part of the contract, not just an external detail.

## Test/Build Signals
The strongest build signal is whether a chosen config combination leaves all required feature macros defined. Runtime signals are stable interrupt behavior, correct cache maintenance, and absence of feature-mismatch issues between BCMA and SSB system variants.
