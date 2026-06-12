# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/find-all-symbols/FindAllSymbols.cpp

## Purpose
Implements AST matcher registration and callbacks that collect top-level classes, records, enums, typedefs, variables, functions, enum constants, and their main-file uses for the symbol database.

## Important APIs/Data Structures
Important helpers are `isInScopedEnum`, `isFullySpecialized`, `GetContexts`, `CreateSymbolInfo`, `FindAllSymbols::registerMatchers`, `run`, and `onEndOfTranslationUnit`. Data is accumulated in `SymbolInfo::SignalMap`.

## Control Flow
`registerMatchers` installs declaration matchers for eligible non-main-file symbols and use matchers for references/type locations in the main file. `run` converts a matched declaration/use into `SymbolInfo`, increments `Seen` or `Used`, and records the current main filename. At translation unit end, symbols are reported and state is reset.

## Dependencies
Depends on `FindAllSymbols.h`, `HeaderMapCollector`, `PathConfig`, `SymbolInfo`, Clang AST declarations/types, ASTMatchers, tooling, source manager, and LLVM filesystem support.

## Integration Points
`FindAllSymbolsAction` owns this callback and registers it with a `MatchFinder`. The resulting symbol data is serialized by reporter implementations and later consumed by include-fixer indexes.

## Risks
The matchers intentionally exclude main-file declarations, member functions, many specialization cases, implicit/instantiated declarations, anonymous records/enums, and scoped enum constants. Context extraction asserts that non-TU/linkage contexts are named declarations. Path resolution failures silently drop symbols.

## Test/Build Signals
Tests should cover C/C++ records, extern "C", typedefs/aliases, enums/constants, functions, variables, template exclusions, inline namespace context behavior, main-file use counts, and diagnostics-error suppression. Build depends on Clang ASTMatchers APIs.
