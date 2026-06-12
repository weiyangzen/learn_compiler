# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/ImplicitConversionInLoopCheck.h

## Purpose
Declares the implicit-conversion-in-loop performance check.

## Important APIs/Data Structures
The class exposes matcher/check hooks and private `reportAndFix` taking AST context, variable declaration, and dereference expression.

## Control Flow
The lifecycle is standard clang-tidy callback flow, gated to C++11.

## Dependencies
Depends on `ClangTidyCheck`.

## Integration Points
Integrated in the performance module.

## Risks
The diagnostic helper name mentions fixing, but implementation currently emits guidance without a concrete fix-it.

## Test/Build Signals
Build/test signals include C++11 language support and helper signature consistency.
