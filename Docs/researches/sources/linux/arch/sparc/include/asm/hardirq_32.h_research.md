# Research: sources/linux/arch/sparc/include/asm/hardirq_32.h

## Purpose
This header publishes SPARC-facing constants, inline helpers, types, or include dispatch needed by other architecture code. The file itself describes the focus as: hardirq.h: 32-bit Sparc hard IRQ support..

## Important APIs And Data Structures
Important macros/constants include `__SPARC_HARDIRQ_H`.

## Control Flow
This header has no runtime control path by itself; its effect comes from preprocessor selection and inline expansion at inclusion sites.

## Dependencies
Direct include dependencies: `asm-generic/hardirq.h`.

## Integration Points
Integration happens through inclusion: architecture C or assembly files pull these declarations to compile against the right SPARC ABI, CPU model, or memory-ordering behavior.

## Risks
Header-level mistakes fan out widely because many translation units may inline or compile against these definitions.

## Test/Build Signals
This header is validated indirectly by successful preprocessing, compilation, and the runtime correctness of code paths that inline or depend on its definitions.
