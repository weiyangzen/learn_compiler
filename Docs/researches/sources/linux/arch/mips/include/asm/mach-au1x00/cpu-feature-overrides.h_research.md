# Research: sources/linux/arch/mips/include/asm/mach-au1x00/cpu-feature-overrides.h

## Purpose
This header fixes the MIPS CPU feature set for the Alchemy Au1x00 family. It tells generic MIPS code which ISA, cache, interrupt, arithmetic, and memory-management capabilities are present or absent so that architecture code compiles with the right assumptions.

## Important APIs/Data Structures
There are no functions or structs. The meaningful interface is the large collection of `cpu_has_*` feature macros and the cache-line size macros for dcache/icache/scache/tcache.

## Control Flow
The control flow is purely preprocessor-driven. Generic MIPS code checks these macros and includes or excludes support for features such as FTLB, MIPS16, DSP, VINT, EVA, guest controls, and various cache behaviors.

## Dependencies
This file depends on being selected by the machine build in place of generic runtime probing. It is conceptually coupled to the Alchemy boot and cache-management code but has no direct include requirements of its own.

## Integration Points
It integrates with the whole low-level MIPS stack: TLB code, exception handling, cache maintenance, atomics, NaN handling, and page-table assumptions. It complements the hardware-facing Alchemy headers by defining the CPU core contract seen by common arch code.

## Risks
A wrong feature bit here can destabilize the platform well beyond the local machine code. The file is also more exhaustive than some older override headers, so omissions are less likely but any stale statement about architectural features would have wide impact.

## Test/Build Signals
Build success comes from generic MIPS code accepting this fixed capability matrix. Runtime signals are stable boot, correct cache/TLB behavior, working LL/SC atomics, and no latent mismatches between expected and actual CPU capabilities.
