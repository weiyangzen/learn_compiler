# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseTrailingReturnTypeCheck.h

## Purpose
Declares `UseTrailingReturnTypeCheck`, including options for transforming functions and lambdas.

## Important APIs/Data Structures
Important data members are `Preprocessor *PP`, `TransformFunctions`, and `TransformLambdas`; the public `TransformLambda` enum supports `All`, `AllExceptAuto`, and `None`.

## Control Flow
The header exposes option storage, matcher registration, preprocessor callback, and diagnostic hooks, plus private `diagOnLambda`.

## Dependencies
Depends on `ClangTidyCheck` and `clang/Lex/Token.h`.

## Integration Points
Integrated with clang-tidy option enum mapping implemented in the `.cpp`, and gated to C++11.

## Risks
The implementation needs a live preprocessor, so callback ordering is a critical assumption.

## Test/Build Signals
Build/test signals include enum option mapping and diagnostics when both function and lambda transforms are disabled.
