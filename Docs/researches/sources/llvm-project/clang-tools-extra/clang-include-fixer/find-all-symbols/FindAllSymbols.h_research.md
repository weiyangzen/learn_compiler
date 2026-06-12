# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/find-all-symbols/FindAllSymbols.h

## Purpose
Declares the AST matcher callback that collects includeable symbols and usage/popularity signals for include-fixer databases.

## Important APIs/Data Structures
`FindAllSymbols` inherits `MatchFinder::MatchCallback`, exposes `registerMatchers`, overrides `run`, and flushes state in `onEndOfTranslationUnit`. It stores current filename, `SignalMap`, reporter pointer, and optional header map collector.

## Control Flow
Clients register matchers on a `MatchFinder`, run a frontend action, and receive reports when each translation unit completes.

## Dependencies
Depends on `SymbolInfo.h`, `SymbolReporter.h`, Clang ASTMatchers, and STL strings. Forward-declares `HeaderMapCollector`.

## Integration Points
Used by `FindAllSymbolsAction` with macro collection and pragma header mapping. Its output is the primary source for YAML symbol indexes.

## Risks
The header notes important collection omissions: main-file declarations and member functions are not collected. Reporter lifetime is external and must exceed matcher callbacks.

## Test/Build Signals
Header compile signal is matcher callback compatibility. Tests should construct an action with a fake reporter and verify collected declarations/uses.
