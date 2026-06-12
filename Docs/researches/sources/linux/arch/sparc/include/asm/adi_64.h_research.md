# Research: sources/linux/arch/sparc/include/asm/adi_64.h

## Purpose
This header publishes SPARC-facing constants, inline helpers, types, or include dispatch needed by other architecture code. The file itself describes the focus as: adi_64.h: ADI related data structures.

## Important APIs And Data Structures
Primary callable symbols include `adi_capable()`, `adi_blksize()`, `adi_nbits()`. Externally declared helpers or entry points include `mdesc_adi_init()`. Named data structures exposed or defined here include `struct adi_caps`, `struct adi_config`. Important macros/constants include `__ASM_SPARC64_ADI_H`.

## Control Flow
This header has no runtime control path by itself; its effect comes from preprocessor selection and inline expansion at inclusion sites. Inline helpers compile into callers directly, so their control flow is inherited by the code that includes this header.

## Dependencies
Direct include dependencies: `linux/types.h`.

## Integration Points
Integration happens through inclusion: architecture C or assembly files pull these declarations to compile against the right SPARC ABI, CPU model, or memory-ordering behavior. Any `extern` declarations here also bind the header to out-of-line architecture code that must provide matching definitions.

## Risks
Header-level mistakes fan out widely because many translation units may inline or compile against these definitions.

## Test/Build Signals
This header is validated indirectly by successful preprocessing, compilation, and the runtime correctness of code paths that inline or depend on its definitions.
