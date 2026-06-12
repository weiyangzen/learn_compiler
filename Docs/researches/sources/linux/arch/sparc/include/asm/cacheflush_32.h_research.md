# Research: sources/linux/arch/sparc/include/asm/cacheflush_32.h

## Purpose
This header publishes SPARC-facing constants, inline helpers, types, or include dispatch needed by other architecture code. The file itself describes the focus as: ifndef _SPARC_CACHEFLUSH_H.

## Important APIs And Data Structures
Primary callable symbols include `flush_dcache_page()`. Externally declared helpers or entry points include `sparc_flush_page_to_ram()`, `sparc_flush_folio_to_ram()`, `flush_user_windows()`, `kill_user_windows()`, `flushw_all()`. Important macros/constants include `_SPARC_CACHEFLUSH_H`, `flush_cache_all`, `flush_cache_mm`, `flush_cache_dup_mm`, `flush_cache_range`, `flush_cache_page`, `flush_icache_range`, `copy_to_user_page`, plus 11 more macros.

## Control Flow
This header has no runtime control path by itself; its effect comes from preprocessor selection and inline expansion at inclusion sites. Inline helpers compile into callers directly, so their control flow is inherited by the code that includes this header. Several wrapper headers in this subtree simply dispatch to the width-specific implementation header selected by preprocessor guards.

## Dependencies
Direct include dependencies: `linux/page-flags.h`, `asm/cachetlb_32.h`.

## Integration Points
Integration happens through inclusion: architecture C or assembly files pull these declarations to compile against the right SPARC ABI, CPU model, or memory-ordering behavior. Any `extern` declarations here also bind the header to out-of-line architecture code that must provide matching definitions.

## Risks
Header-level mistakes fan out widely because many translation units may inline or compile against these definitions.

## Test/Build Signals
This header is validated indirectly by successful preprocessing, compilation, and the runtime correctness of code paths that inline or depend on its definitions.
