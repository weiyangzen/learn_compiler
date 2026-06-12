# Research: sources/linux/arch/sparc/include/asm/cacheflush_64.h

## Purpose
This header publishes SPARC-facing constants, inline helpers, types, or include dispatch needed by other architecture code. The file itself describes the focus as: ifndef _SPARC64_CACHEFLUSH_H.

## Important APIs And Data Structures
Primary callable symbols include `flush_dcache_page()`. Externally declared helpers or entry points include `__flushw_user()`, `flush_icache_range()`, `__flush_icache_page()`, `__flush_dcache_page()`, `flush_dcache_folio_impl()`, `smp_flush_dcache_folio_impl()`, `flush_dcache_folio_all()`, `__flush_dcache_range()`, plus 2 more declarations. Important macros/constants include `_SPARC64_CACHEFLUSH_H`, `flushw_all`, `flushw_user`, `flush_user_windows`, `flush_register_windows`, `flush_cache_mm`, `flush_cache_dup_mm`, `flush_cache_range`, plus 12 more macros.

## Control Flow
This header has no runtime control path by itself; its effect comes from preprocessor selection and inline expansion at inclusion sites. Conditional compilation selects different definitions for 32-bit versus 64-bit or feature-enabled builds. Inline helpers compile into callers directly, so their control flow is inherited by the code that includes this header.

## Dependencies
Direct include dependencies: `asm/page.h`, `linux/mm.h`.

## Integration Points
Integration happens through inclusion: architecture C or assembly files pull these declarations to compile against the right SPARC ABI, CPU model, or memory-ordering behavior. Any `extern` declarations here also bind the header to out-of-line architecture code that must provide matching definitions.

## Risks
Header-level mistakes fan out widely because many translation units may inline or compile against these definitions. Conditional selection must stay consistent with the active architecture mode or callers can compile against the wrong implementation contract.

## Test/Build Signals
This header is validated indirectly by successful preprocessing, compilation, and the runtime correctness of code paths that inline or depend on its definitions.
