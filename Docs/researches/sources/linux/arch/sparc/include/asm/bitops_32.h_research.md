# Research: sources/linux/arch/sparc/include/asm/bitops_32.h

## Purpose
This header publishes SPARC-facing constants, inline helpers, types, or include dispatch needed by other architecture code. The file itself describes the focus as: bitops.h: Bit string operations on the Sparc..

## Important APIs And Data Structures
Primary callable symbols include `test_and_set_bit()`, `set_bit()`, `test_and_clear_bit()`, `clear_bit()`, `test_and_change_bit()`, `change_bit()`. Externally declared helpers or entry points include `sp32___set_bit()`, `sp32___clear_bit()`, `sp32___change_bit()`. Important macros/constants include `_SPARC_BITOPS_H`.

## Control Flow
This header has no runtime control path by itself; its effect comes from preprocessor selection and inline expansion at inclusion sites. Inline helpers compile into callers directly, so their control flow is inherited by the code that includes this header.

## Dependencies
Direct include dependencies: `linux/compiler.h`, `asm/byteorder.h`, `asm-generic/bitops/non-atomic.h`, `asm-generic/bitops/ffz.h`, `asm-generic/bitops/__ffs.h`, `asm-generic/bitops/sched.h`, `asm-generic/bitops/ffs.h`, `asm-generic/bitops/fls.h`, `asm-generic/bitops/__fls.h`, `asm-generic/bitops/fls64.h`, plus 4 more headers.

## Integration Points
Integration happens through inclusion: architecture C or assembly files pull these declarations to compile against the right SPARC ABI, CPU model, or memory-ordering behavior. Any `extern` declarations here also bind the header to out-of-line architecture code that must provide matching definitions.

## Risks
Header-level mistakes fan out widely because many translation units may inline or compile against these definitions.

## Test/Build Signals
This header is validated indirectly by successful preprocessing, compilation, and the runtime correctness of code paths that inline or depend on its definitions.
