# Research: sources/llvm-project/clang-tools-extra/clangd/InlayHints.cpp

## Purpose
This file implements clangd's inlay hint generation. It walks the AST and emits parameter-name, mutable-reference, default-argument, deduced-type, designator, and block-end hints as LSP `InlayHint` values.

## Important APIs/Data Structures
The main internal type is `InlayHintVisitor`, a `RecursiveASTVisitor` holding output storage, `ASTContext`, `syntax::TokenBuffer`, current `Config`, optional restrict range, main-file buffer, `HeuristicResolver`, printing policy, and `InlayHintOptions`. Helpers include `HintSide`, `Callee`, `summarizeExpr()`, `maybeDesugar()`, `joinAndTruncate()`, and parameter-name/reference decision routines. The exported API is `inlayHints(ParsedAST&, std::optional<Range>, InlayHintOptions)`.

## Control Flow
`inlayHints()` returns early if inlay hints are disabled, constructs `InlayHintVisitor`, traverses `AST.getASTContext()`, sorts results, removes duplicates, and returns them. Visitor callbacks identify syntactic contexts: calls and constructors route through `processCall()`, vars/lambdas/functions/type-locs route through `addTypeHint()` or return-type hints, init-lists route through designator helpers, and compound statements/declarations route through block-end helpers. `addInlayHint()` converts source ranges to main-file LSP ranges via token spelling, checks category config and restrict range, computes padding from prefix/suffix spacing, and appends the protocol object.

## Dependencies
The implementation depends on clang AST nodes, `RecursiveASTVisitor`, token buffers, lexer/source-manager utilities, clangd `Config`, `ParsedAST`, `Protocol`, `SourceCode`, and `HeuristicResolver`. Designator inference delegates to clang-tidy's `DesignatedInitializers` utility. Type printing relies on Clang `PrintingPolicy` and diagnostic desugaring.

## Integration Points
This code integrates with clangd's LSP layer through `Protocol::InlayHint`, with config through `Config::current().InlayHints`, and with parsing through `ParsedAST` accessors. It also benefits from `ParsedAST`'s `HeuristicResolver`, especially for dependent calls/types and forwarding parameters.

## Risks
Macro and non-main-file locations are intentionally skipped when token spelling cannot be mapped exactly, so some valid hints disappear around macro expansions. Parameter hints depend on resolver uniqueness and heuristics for setters, builtins, parameter packs, comments, and forwarding chains. Type hints trade off sugared and desugared names and may be suppressed by length limits. Block-end hints only appear for main-file brace ranges with simple trailing text, so formatting changes affect output. Designator hints depend on clang-tidy semantic/syntactic init-list matching.

## Test/Build Signals
Useful tests include parameter hints for normal calls, functors, constructors, explicit-object parameters, default arguments, setters/builtins, comments suppressing hints, dependent templates, structured bindings, `auto`/`decltype`, aggregate designators, macro expansions, and block-end thresholds. Build signals include AST API drift, `InlayHintKind` config mapping changes, and clang-tidy utility signature changes.
