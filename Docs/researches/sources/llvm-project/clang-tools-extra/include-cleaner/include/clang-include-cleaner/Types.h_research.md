# Research: sources/llvm-project/clang-tools-extra/include-cleaner/include/clang-include-cleaner/Types.h

## Purpose
Defines core public data structures used by include-cleaner to model symbols, references, headers, include directives, and include lookup state.

## Important APIs/data structures
Defines `Macro`, `Symbol`, `RefType`, `SymbolReference`, `Header`, `Include`, `Includes`, and LLVM `DenseMapInfo` specializations for `Symbol`, `Macro`, and `Header`.

## Control flow
`Includes` records search directories and include directives, then supports matching provider `Header`s against includes by physical file, standard spelling, or verbatim spelling.

## Dependencies
Depends on clang file/source-location types, standard library header mapping, LLVM containers, strings, and variants.

## Integration points
Shared across analysis, recording, provider finding, reporting, and the CLI.

## Risks
Variant order must match enum order. Matching physical and verbatim headers is heuristic around search paths and can be affected by symlinks or path normalization.

## Test/build signals
Unit tests and CLI lit tests around unused/missing includes exercise these structures indirectly.
