# Research: sources/linux/arch/sparc/include/asm/compat_signal.h

## Purpose
This header publishes SPARC-facing constants, inline helpers, types, or include dispatch needed by other architecture code. The file itself describes the focus as: ifndef _COMPAT_SIGNAL_H.

## Important APIs And Data Structures
Named data structures exposed or defined here include `struct __new_sigaction32`, `struct __old_sigaction32`. Important macros/constants include `_COMPAT_SIGNAL_H`.

## Control Flow
This header has no runtime control path by itself; its effect comes from preprocessor selection and inline expansion at inclusion sites. Conditional compilation selects different definitions for 32-bit versus 64-bit or feature-enabled builds.

## Dependencies
Direct include dependencies: `linux/compat.h`, `asm/signal.h`.

## Integration Points
Integration happens through inclusion: architecture C or assembly files pull these declarations to compile against the right SPARC ABI, CPU model, or memory-ordering behavior.

## Risks
Header-level mistakes fan out widely because many translation units may inline or compile against these definitions. Conditional selection must stay consistent with the active architecture mode or callers can compile against the wrong implementation contract.

## Test/Build Signals
This header is validated indirectly by successful preprocessing, compilation, and the runtime correctness of code paths that inline or depend on its definitions.
