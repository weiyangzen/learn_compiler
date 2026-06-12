# Research: sources/linux/arch/sparc/include/asm/cpudata.h

## Purpose
This header publishes SPARC-facing constants, inline helpers, types, or include dispatch needed by other architecture code. The file itself describes the focus as: ifndef ___ASM_SPARC_CPUDATA_H.

## Important APIs And Data Structures
Important macros/constants include `___ASM_SPARC_CPUDATA_H`.

## Control Flow
This header has no runtime control path by itself; its effect comes from preprocessor selection and inline expansion at inclusion sites. Conditional compilation selects different definitions for 32-bit versus 64-bit or feature-enabled builds. Several wrapper headers in this subtree simply dispatch to the width-specific implementation header selected by preprocessor guards.

## Dependencies
Direct include dependencies: `linux/threads.h`, `linux/percpu.h`, `asm/cpudata_64.h`, `asm/cpudata_32.h`.

## Integration Points
Integration happens through inclusion: architecture C or assembly files pull these declarations to compile against the right SPARC ABI, CPU model, or memory-ordering behavior.

## Risks
Header-level mistakes fan out widely because many translation units may inline or compile against these definitions. Conditional selection must stay consistent with the active architecture mode or callers can compile against the wrong implementation contract.

## Test/Build Signals
This header is validated indirectly by successful preprocessing, compilation, and the runtime correctness of code paths that inline or depend on its definitions.
