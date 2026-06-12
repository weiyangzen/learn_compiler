# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SizeofContainerCheck.cpp

## Purpose
Warns when `sizeof(container)` is used where the programmer probably meant container element count or storage size rather than the C++ object size.

## Important APIs/Data Structures
`SizeofContainerCheck` is a C++-only `ClangTidyCheck` using AST matchers for `sizeof` expressions on record types with container-like `size()` members. Includes visible here: `SizeofContainerCheck.h`, `clang/ASTMatchers/ASTMatchFinder.h`. Defined functions/methods include `SizeofContainerCheck::registerMatchers`, `SizeofContainerCheck::check`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `sizeof() doesn't return the size of the `.

## Control Flow
Matcher registration finds `sizeof` on expressions/types that look like containers while excluding ARRAYSIZE-style array patterns; `check()` reports the suspicious `sizeof` usage.

## Dependencies
Depends on `ClangTidyCheck`, AST matchers, C++ language options, and unary expression/type trait AST nodes. Includes visible here: `SizeofContainerCheck.h`, `clang/ASTMatchers/ASTMatchFinder.h`. Defined functions/methods include `SizeofContainerCheck::registerMatchers`, `SizeofContainerCheck::check`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `sizeof() doesn't return the size of the `.

## Integration Points
Runs only in C++ and integrates with clang-tidy through normal matcher registration and diagnostic emission.

## Risks
Container detection is heuristic; custom classes with `size()` but meaningful object-size usage can false positive, while wrappers without recognizable members can be missed.

## Test/Build Signals
Build/test signals include C++ gating, ARRAYSIZE exclusion, record/container matching, and diagnostic location on the `sizeof` expression.
