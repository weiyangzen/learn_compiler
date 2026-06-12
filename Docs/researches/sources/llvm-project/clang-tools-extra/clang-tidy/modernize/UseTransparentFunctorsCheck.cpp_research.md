# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseTransparentFunctorsCheck.cpp

## Purpose
Implements a C++14 check that prefers transparent standard functors such as `std::less<>` over explicitly typed functors like `std::less<T>`.

## Important APIs/Data Structures
Important pieces are the `SafeMode` option, the `TransparentFunctors` class-template matcher, bound `FunctorClass`, `Functor`, `FunctorParentLoc`, and helper `getInnerTypeLocAs`.

## Control Flow
The check matches non-transparent functors used as template arguments and, outside safe mode, constructed functors. Template-argument matches get a fix-it that removes the inner template argument.

## Dependencies
Depends on clang AST matchers and template type-location APIs.

## Integration Points
Integrated as a C++14 modernize check because transparent functors are available from C++14 onward.

## Risks
Risks include char pointer versus string comparison behavior, default template arguments, invalid type locations, and constructor diagnostics that intentionally avoid fix-its.

## Test/Build Signals
Build/test signals should cover all listed standard functors, safe mode, pointer-to-character exclusion, default arguments, and constructed functor warning-only behavior.
