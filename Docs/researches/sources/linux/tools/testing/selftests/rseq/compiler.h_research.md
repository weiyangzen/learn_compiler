# Research: sources/linux/tools/testing/selftests/rseq/compiler.h

## Purpose
This header provides small compiler helpers used by rseq inline assembly code, especially workarounds for known `asm goto` compiler miscompilations.

## Important APIs/Data Structures
`rseq_after_asm_goto()` emits an empty volatile asm with a memory clobber after `asm goto` fallthrough and labels. `RSEQ_COMBINE_TOKENS()` concatenates tokens for generated symbol names. `rseq_unqual_scalar_typeof()` strips volatile/qualifier effects from scalar expressions using C++ type traits or C11 `_Generic`.

## Control Flow
There is no runtime control flow. Preprocessor branches select C++ or C implementations of the unqualified type helper.

## Dependencies
The header depends on compiler support for inline asm and either C11 `_Generic` or C++ type traits in including contexts. It is included by rseq headers that emit architecture-specific inline assembly.

## Integration Points
The token-combining macros are used by `rseq-bits-template.h` to construct suffixed primitive names. `rseq_after_asm_goto()` is used by architecture bits headers after asm-goto blocks and labels.

## Risks
The helpers intentionally apply broadly, not just to compilers known to be affected. Removing or weakening the memory clobber can revive subtle optimizer bugs around rseq critical sections.

## Test/Build Signals
Build failures would usually appear in architecture bits headers that depend on these macros. Runtime signal is indirect: rseq primitive tests should remain stable under optimized builds.
