# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/find-all-symbols/FindAllSymbolsAction.h

## Purpose
Declares the frontend action and action factory used to run find-all-symbols collection under Clang tooling.

## Important APIs/Data Structures
`FindAllSymbolsAction` derives from `ASTFrontendAction` and owns `MatchFinder`, `HeaderMapCollector`, `PragmaCommentHandler`, and `FindAllSymbols`. `FindAllSymbolsActionFactory` creates actions with a reporter and optional regex header map.

## Control Flow
Tooling asks the factory for a new action per translation unit. The action creates an AST consumer and preprocessor hooks in its implementation.

## Dependencies
Depends on `FindAllSymbols.h`, `HeaderMapCollector.h`, `PragmaCommentHandler.h`, Clang ASTMatchers, frontend action/compiler instance, tooling, LLVM `StringRef`, and memory utilities.

## Integration Points
Used by the find-all-symbols standalone tool and any tests that need a ready-made collection action. Feeds symbol reports to include-fixer databases.

## Risks
The reporter pointer is non-owning. Regex header map data must outlive the factory/action construction path. The action bundles several concerns, so constructor order matters for members that reference earlier members.

## Test/Build Signals
Compile signal is factory compatibility with `tooling::FrontendActionFactory`. Behavioral tests should verify per-TU fresh action creation and reporter output.
