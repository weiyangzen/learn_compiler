# Research: sources/linux/arch/sparc/include/asm/bitops_64.h

## Purpose
This header publishes SPARC-facing constants, inline helpers, types, or include dispatch needed by other architecture code. The file itself describes the focus as: bitops.h: Bit string operations on the V9..

## Important APIs And Data Structures
Externally declared helpers or entry points include `test_and_set_bit()`, `test_and_clear_bit()`, `test_and_change_bit()`, `set_bit()`, `clear_bit()`, `change_bit()`, `fls()`, `__fls()`, plus 6 more declarations. Important macros/constants include `_SPARC64_BITOPS_H`.

## Control Flow
This header has no runtime control path by itself; its effect comes from preprocessor selection and inline expansion at inclusion sites.

## Dependencies
Direct include dependencies: `linux/compiler.h`, `asm/byteorder.h`, `asm/barrier.h`, `asm-generic/bitops/non-atomic.h`, `asm-generic/bitops/fls64.h`, `asm-generic/bitops/ffz.h`, `asm-generic/bitops/sched.h`, `asm-generic/bitops/const_hweight.h`, `asm-generic/bitops/lock.h`, `asm-generic/bitops/le.h`, plus 1 more headers.

## Integration Points
Integration happens through inclusion: architecture C or assembly files pull these declarations to compile against the right SPARC ABI, CPU model, or memory-ordering behavior. Any `extern` declarations here also bind the header to out-of-line architecture code that must provide matching definitions.

## Risks
Header-level mistakes fan out widely because many translation units may inline or compile against these definitions.

## Test/Build Signals
This header is validated indirectly by successful preprocessing, compilation, and the runtime correctness of code paths that inline or depend on its definitions.
