# Research: sources/linux/arch/sparc/include/asm/asm-prototypes.h

## Purpose
This header publishes SPARC-facing constants, inline helpers, types, or include dispatch needed by other architecture code. The file itself describes the focus as: undef memcpy.

## Important APIs And Data Structures
Externally declared helpers or entry points include `VISenter()`, `__attribute__()`, `__multi3()`, `__ashldi3()`, `__lshrdi3()`, `__ashrdi3()`.

## Control Flow
This header has no runtime control path by itself; its effect comes from preprocessor selection and inline expansion at inclusion sites.

## Dependencies
Direct include dependencies: `linux/atomic.h`, `linux/uaccess.h`, `asm/atomic.h`, `asm/cacheflush.h`, `asm/checksum.h`, `asm/delay.h`, `asm/ftrace.h`, `asm/oplib.h`, `asm/pgtable.h`, `asm/trap_block.h`.

## Integration Points
Integration happens through inclusion: architecture C or assembly files pull these declarations to compile against the right SPARC ABI, CPU model, or memory-ordering behavior. Any `extern` declarations here also bind the header to out-of-line architecture code that must provide matching definitions.

## Risks
Header-level mistakes fan out widely because many translation units may inline or compile against these definitions.

## Test/Build Signals
This header is validated indirectly by successful preprocessing, compilation, and the runtime correctness of code paths that inline or depend on its definitions.
