# Research: sources/llvm-project/clang-tools-extra/include-cleaner/lib/Types.cpp

## Purpose
Implements printing, naming, ordering, path normalization, include quoting, and include matching for include-cleaner core types.

## Important APIs/data structures
Implements `Symbol::name`, stream operators for `Symbol`, `Header`, `Include`, `SymbolReference`, `RefType`, and `SymbolLocation`, `Include::quote`, `normalizePath`, and `Includes` methods.

## Control flow
`Includes::addSearchDirectory` records normalized include roots. `Includes::add` stores an include, indexes it by spelling, line, resolved file, and alternate relative spellings. `Includes::match` matches provider headers against these indexes depending on header kind.

## Dependencies
Depends on `Types.h`, `TypesInternal.h`, clang AST/file types, and LLVM path/string/output utilities.

## Integration points
Used across recording, analysis, provider matching, reporting, and tool output.

## Risks
`Symbol::name` assumes declaration symbols are named declarations. Alternate spelling heuristics rely on lexical path consistency between header search paths and resolved file names.

## Test/build signals
CLI tests for replacing `foobar.h` with `foo.h`, multiple providers, and path-based filtering indirectly exercise this logic.
