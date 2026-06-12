# Research: sources/linux/arch/sparc/include/asm/cmpxchg_64.h

## Purpose
This header publishes SPARC-facing constants, inline helpers, types, or include dispatch needed by other architecture code. The file itself describes the focus as: 64-bit atomic xchg() and cmpxchg() definitions..

## Important APIs And Data Structures
Primary callable symbols include `__cmpxchg_u32()`, `xchg32()`, `xchg64()`, `xchg16()`, `__arch_xchg()`, `__cmpxchg_u64()`, `__cmpxchg_u8()`, `__cmpxchg()`, plus 1 more symbols. Externally declared helpers or entry points include `__volatile__()`, `__xchg_called_with_bad_pointer()`, `xchg16()`, `xchg32()`, `xchg64()`, `__cmpxchg_called_with_bad_pointer()`, `__cmpxchg_u8()`, `__cmpxchg_u32()`, plus 2 more declarations. Important macros/constants include `__ARCH_SPARC64_CMPXCHG__`, `arch_xchg`, `arch_cmpxchg`, `arch_cmpxchg_local`, `arch_cmpxchg64_local`, `arch_cmpxchg64`.

## Control Flow
This header has no runtime control path by itself; its effect comes from preprocessor selection and inline expansion at inclusion sites. Inline helpers compile into callers directly, so their control flow is inherited by the code that includes this header.

## Dependencies
Direct include dependencies: `asm-generic/cmpxchg-local.h`.

## Integration Points
Integration happens through inclusion: architecture C or assembly files pull these declarations to compile against the right SPARC ABI, CPU model, or memory-ordering behavior. Any `extern` declarations here also bind the header to out-of-line architecture code that must provide matching definitions.

## Risks
Header-level mistakes fan out widely because many translation units may inline or compile against these definitions.

## Test/Build Signals
This header is validated indirectly by successful preprocessing, compilation, and the runtime correctness of code paths that inline or depend on its definitions.
