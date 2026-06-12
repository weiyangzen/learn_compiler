# Research: sources/linux/arch/sparc/include/asm/ecc.h

## Purpose
This header publishes SPARC-facing constants, inline helpers, types, or include dispatch needed by other architecture code. The file itself describes the focus as: ecc.h: Definitions and defines for the external cache/memory.

## Important APIs And Data Structures
Important macros/constants include `_SPARC_ECC_H`, `ECC_ENABLE`, `ECC_FSTATUS`, `ECC_FADDR`, `ECC_DIGNOSTIC`, `ECC_MBAENAB`, `ECC_DMESG`, `ECC_MBAE_SBUS`, plus 22 more macros.

## Control Flow
This header has no runtime control path by itself; its effect comes from preprocessor selection and inline expansion at inclusion sites.

## Dependencies
Dependencies are implicit in the surrounding architecture subtree and the symbols imported through includes.

## Integration Points
Integration happens through inclusion: architecture C or assembly files pull these declarations to compile against the right SPARC ABI, CPU model, or memory-ordering behavior.

## Risks
Header-level mistakes fan out widely because many translation units may inline or compile against these definitions.

## Test/Build Signals
This header is validated indirectly by successful preprocessing, compilation, and the runtime correctness of code paths that inline or depend on its definitions.
