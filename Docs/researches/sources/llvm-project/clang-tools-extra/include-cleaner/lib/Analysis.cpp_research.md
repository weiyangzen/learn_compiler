# Research: sources/llvm-project/clang-tools-extra/include-cleaner/lib/Analysis.cpp

## Purpose
Implements the public include-cleaner analysis pipeline: symbol walking, include classification, and edit generation.

## Important APIs/data structures
Implements `walkUsed`, `analyze`, and `fixIncludes`. Uses `SymbolReference`, `Header`, `Includes`, `PragmaIncludes`, `UsedSymbolCB`, `AnalysisResults`, `spellHeader`, and clang-format replacements.

## Control flow
`walkUsed` traverses AST roots and macro references, filters references to main/preamble file, handles scratch-space macro concatenation, and calls back with providers from `headersForSymbol`. `analyze` marks matching includes as used, records missing explicit providers, filters ignored/resource/main headers, and produces unused/missing results. `fixIncludes` encodes include removals/insertions as clang-format cleanup replacements and applies them.

## Dependencies
Depends on `AnalysisInternal.h`, public include-cleaner headers, clang AST/source/header-search/format/tooling APIs, LLVM containers, and error utilities.

## Integration points
Called by the CLI and available to library clients. Relies on `Record` output, provider ranking from `FindHeaders.cpp`, and spelling from `IncludeSpeller.cpp`.

## Risks
The logic deliberately ignores implicit/ambiguous missing includes, self-referential macros, resource-dir headers, and private-public mappings. Divergence from `HTMLReport.cpp` is noted in comments.

## Test/build signals
CLI tests for insert/remove behavior, filters, and edit output are the main regression signals.
