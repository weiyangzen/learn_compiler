# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/ExceptionSpecAnalyzer.h

## Purpose
Declares `ExceptionSpecAnalyzer`, which classifies a function declaration's exception specification as throwing, non-throwing, or unknown.

## Important APIs/Data Structures
Defines `State`, public `analyze(const FunctionDecl *)`, private `DefaultableMemberKind`, `SkipMethods`, analysis helpers for functions, records, bases, fields, and defaultable member classification, plus a `DenseMap` cache.

## Control Flow
The header lays out a two-level analysis: function exception-spec interpretation and synthesized/defaulted member analysis through record structure. Implementation details live in the `.cpp` file.

## Dependencies
Includes `clang/AST/DeclCXX.h` and LLVM `DenseMap`.

## Integration Points
Part of `clangTidyUtils`; checks can instantiate the analyzer when declared exception behavior is enough and body analysis is unnecessary or unavailable.

## Risks
The interface does not expose why a state is unknown. Consumers must decide how conservative to be when receiving `Unknown`.

## Test/Build Signals
Compilation validates declarations. Functional testing should be done through direct unit tests or clang-tidy checks that rely on exception-spec classification.
