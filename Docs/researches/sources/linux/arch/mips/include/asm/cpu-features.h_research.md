# Research: sources/linux/arch/mips/include/asm/cpu-features.h

## Purpose
For more details.

## Important APIs/Data Structures
Important macros/constants: __ASM_CPU_FEATURES_H, __ase, __isa, __opt, __isa_ge_and_ase, __isa_ge_and_opt, __isa_ge_or_ase, __isa_ge_or_opt, __isa_lt_and_ase, __isa_lt_and_opt, __isa_ge_and_flag, __isa_ge_or_flag.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as __ASM_CPU_FEATURES_H, __ase, __isa, __opt, __isa_ge_and_ase, __isa_ge_and_opt, __isa_ge_or_ase, __isa_ge_or_opt.

## Dependencies
Direct includes: asm/cpu.h, asm/cpu-info.h, asm/isa-rev.h, cpu-feature-overrides.h.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
