# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/find-all-symbols/FindAllSymbolsAction.cpp

## Purpose
Implements the frontend action wiring for find-all-symbols: AST matchers, pragma header mapping, and macro callbacks.

## Important APIs/Data Structures
Defines `FindAllSymbolsAction` constructor and `CreateASTConsumer`. It owns `HeaderMapCollector`, `PragmaCommentHandler`, `FindAllSymbols`, and a `MatchFinder`.

## Control Flow
Construction initializes helper objects and registers AST matchers. `CreateASTConsumer` registers the pragma comment handler and `FindAllMacros` preprocessor callbacks, then returns the matcher's AST consumer.

## Dependencies
Depends on `FindAllSymbolsAction.h`, `FindAllMacros.h`, Clang preprocessor/PPCallbacks, and LLVM STL extras.

## Integration Points
Created by `FindAllSymbolsActionFactory` for tooling runs. It combines macro and AST symbol collection into one frontend action that reports through the same `SymbolReporter`.

## Risks
The comment handler and callbacks depend on owned collector/reporter lifetimes within the action. If compiler preprocessing order changes, pragma mappings must be registered before relevant includes/macros are processed.

## Test/Build Signals
Tests should run the action on synthetic source and verify both AST symbols and macros are reported with header remappings. Build requires Clang Frontend and Lex APIs.
