# Research: sources/linux/arch/mips/include/asm/mach-ath79/cpu-feature-overrides.h

## Purpose
This header pins the MIPS CPU feature model for AR71xx/AR724x/AR913x-class systems. It overrides generic capability probing with fixed compile-time properties so the kernel uses the right cache, TLB, ISA, and atomic-operation assumptions for this machine family.

## Important APIs/Data Structures
There are no functions or structs. The API surface is the set of `cpu_has_*` feature macros and cache-line size macros such as `cpu_dcache_line_size()` and `cpu_icache_line_size()`.

## Control Flow
Control flow happens in preprocessor space: generic MIPS code includes this header and compiles different code paths based on the declared feature matrix. That affects cache management, exception support, LL/SC usage, prefetch behavior, and whether 32-bit or 64-bit assumptions are allowed.

## Dependencies
The header is conceptually derived from the generic MIPS CPU feature contract and must align with the rest of the arch code that consumes these macros. It has no direct include dependencies beyond being selected by the machine build.

## Integration Points
It integrates with low-level MIPS memory-management, cache, exception, and atomic code. For ATH79 specifically, it complements `kernel-entry-init.h` and `ath79.h` by ensuring the generic arch layer treats the CPU core consistently with the SoC support code.

## Risks
If any fixed feature bit is wrong, failures will often be deep and non-obvious: cache corruption, incorrect exception handling, or broken synchronization primitives. Because the file says both `mips32r1` and `mips32r2` are present, consumers must already understand that dual declaration style.

## Test/Build Signals
The build signal is whether generic MIPS code compiles cleanly with these overrides. Runtime confidence comes from stable early boot, working atomic operations, sane cache behavior, and absence of feature-mismatch faults under load.
