# Research: sources/linux/arch/sparc/include/asm/fpumacro.h

## Purpose
This header publishes SPARC-facing constants, inline helpers, types, or include dispatch needed by other architecture code. The file itself describes the focus as: fpumacro.h: FPU related macros..

## Important APIs And Data Structures
Primary callable symbols include `fprs_read()`, `fprs_write()`. Externally declared helpers or entry points include `__volatile__()`. Named data structures exposed or defined here include `struct fpustate`. Important macros/constants include `_SPARC64_FPUMACRO_H`, `FPUSTATE`.

## Control Flow
This header has no runtime control path by itself; its effect comes from preprocessor selection and inline expansion at inclusion sites. Inline helpers compile into callers directly, so their control flow is inherited by the code that includes this header.

## Dependencies
Direct include dependencies: `asm/asi.h`, `asm/visasm.h`.

## Integration Points
Integration happens through inclusion: architecture C or assembly files pull these declarations to compile against the right SPARC ABI, CPU model, or memory-ordering behavior. Any `extern` declarations here also bind the header to out-of-line architecture code that must provide matching definitions.

## Risks
Header-level mistakes fan out widely because many translation units may inline or compile against these definitions.

## Test/Build Signals
This header is validated indirectly by successful preprocessing, compilation, and the runtime correctness of code paths that inline or depend on its definitions.
