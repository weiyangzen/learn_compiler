# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/ExceptionAnalyzer.h

## Purpose
Declares `ExceptionAnalyzer`, a configurable utility that determines whether a function or statement can throw and tracks known escaping exception types.

## Important APIs/Data Structures
Defines `ExceptionAnalyzer::State` with `Throwing`, `NotThrowing`, and `Unknown`. Defines `CallStack`, nested `ExceptionInfo`, `ThrowInfo`, and `Throwables`. Public configuration methods include `assumeUnannotatedFunctionsAsThrowing`, `assumeMissingDefinitionsFunctionsAsThrowing`, `ignoreBadAlloc`, and `ignoreExceptions`. Public analysis entry points are `analyze(const FunctionDecl *)` and `analyze(const Stmt *)`.

## Control Flow
The header exposes the recursive analysis shape through private `throwsException`, `analyzeImpl`, and templated `analyzeDispatch` declarations. `ExceptionInfo` methods support registering exceptions, merging states, filtering caught/ignored exceptions, clearing state, and detecting unknown elements.

## Dependencies
Includes Clang AST context and matcher headers, plus LLVM `SmallSet`, `SmallVector`, and `StringSet`.

## Integration Points
Part of `clangTidyUtils`; consumers instantiate and configure the analyzer before querying function or statement throwing behavior.

## Risks
The API exposes `const Type *` keys and `SourceLocation` stacks, so results are tied to one AST context. `State::Throwing` does not guarantee the known type set is exhaustive when unknown elements are present.

## Test/Build Signals
Compilation validates the interface. Consumer tests should check configuration toggles, state transitions, and interpretation of `containsUnknownElements`.
