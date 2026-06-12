# Research: sources/linux/arch/sparc/include/asm/atomic_32.h

## Purpose
This header publishes SPARC-facing constants, inline helpers, types, or include dispatch needed by other architecture code. The file itself describes the focus as: atomic.h: These still suck, but the I-cache hit rate is higher..

## Important APIs And Data Structures
Externally declared helpers or entry points include `arch_atomic_add_return()`, `arch_atomic_fetch_add()`, `arch_atomic_fetch_and()`, `arch_atomic_fetch_or()`, `arch_atomic_fetch_xor()`, `arch_atomic_cmpxchg()`, `arch_atomic_xchg()`, `arch_atomic_fetch_add_unless()`, plus 1 more declarations. Important macros/constants include `__ARCH_SPARC_ATOMIC__`, `arch_atomic_add_return`, `arch_atomic_fetch_add`, `arch_atomic_fetch_and`, `arch_atomic_fetch_or`, `arch_atomic_fetch_xor`, `arch_atomic_cmpxchg`, `arch_atomic_xchg`, plus 10 more macros.

## Control Flow
This header has no runtime control path by itself; its effect comes from preprocessor selection and inline expansion at inclusion sites.

## Dependencies
Direct include dependencies: `linux/types.h`, `asm/cmpxchg.h`, `asm/barrier.h`, `asm-generic/atomic64.h`.

## Integration Points
Integration happens through inclusion: architecture C or assembly files pull these declarations to compile against the right SPARC ABI, CPU model, or memory-ordering behavior. Any `extern` declarations here also bind the header to out-of-line architecture code that must provide matching definitions.

## Risks
Header-level mistakes fan out widely because many translation units may inline or compile against these definitions.

## Test/Build Signals
This header is validated indirectly by successful preprocessing, compilation, and the runtime correctness of code paths that inline or depend on its definitions.
