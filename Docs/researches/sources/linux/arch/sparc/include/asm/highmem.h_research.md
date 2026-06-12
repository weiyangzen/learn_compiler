# Research: sources/linux/arch/sparc/include/asm/highmem.h

## Purpose
This header publishes SPARC-facing constants, inline helpers, types, or include dispatch needed by other architecture code. The file itself describes the focus as: highmem.h: virtual kernel memory mappings for high memory.

## Important APIs And Data Structures
Important macros/constants include `_ASM_HIGHMEM_H`, `kmap_prot`, `LAST_PKMAP`, `PKMAP_SIZE`, `PKMAP_BASE`, `LAST_PKMAP_MASK`, `PKMAP_NR`, `PKMAP_ADDR`, plus 6 more macros.

## Control Flow
This header has no runtime control path by itself; its effect comes from preprocessor selection and inline expansion at inclusion sites. Conditional compilation selects different definitions for 32-bit versus 64-bit or feature-enabled builds.

## Dependencies
Direct include dependencies: `linux/interrupt.h`, `linux/pgtable.h`, `asm/vaddrs.h`, `asm/pgtsrmmu.h`.

## Integration Points
Integration happens through inclusion: architecture C or assembly files pull these declarations to compile against the right SPARC ABI, CPU model, or memory-ordering behavior.

## Risks
Header-level mistakes fan out widely because many translation units may inline or compile against these definitions. Conditional selection must stay consistent with the active architecture mode or callers can compile against the wrong implementation contract. Existing maintenance markers suggest known gaps or deferred cleanup.

## Test/Build Signals
This header is validated indirectly by successful preprocessing, compilation, and the runtime correctness of code paths that inline or depend on its definitions.
