# Research: sources/linux/arch/sparc/include/asm/futex_64.h

## Purpose
This header publishes SPARC-facing constants, inline helpers, types, or include dispatch needed by other architecture code. The file itself describes the focus as: ifndef _SPARC64_FUTEX_H.

## Important APIs And Data Structures
Primary callable symbols include `__volatile__()`, `futex_atomic_cmpxchg_inatomic()`, `arch_futex_atomic_op_inuser()`. Externally declared helpers or entry points include `__volatile__()`. Important macros/constants include `_SPARC64_FUTEX_H`, `__futex_cas_op`.

## Control Flow
This header has no runtime control path by itself; its effect comes from preprocessor selection and inline expansion at inclusion sites. Inline helpers compile into callers directly, so their control flow is inherited by the code that includes this header.

## Dependencies
Direct include dependencies: `linux/futex.h`, `linux/uaccess.h`, `asm/errno.h`.

## Integration Points
Integration happens through inclusion: architecture C or assembly files pull these declarations to compile against the right SPARC ABI, CPU model, or memory-ordering behavior. Any `extern` declarations here also bind the header to out-of-line architecture code that must provide matching definitions.

## Risks
Header-level mistakes fan out widely because many translation units may inline or compile against these definitions.

## Test/Build Signals
This header is validated indirectly by successful preprocessing, compilation, and the runtime correctness of code paths that inline or depend on its definitions.
