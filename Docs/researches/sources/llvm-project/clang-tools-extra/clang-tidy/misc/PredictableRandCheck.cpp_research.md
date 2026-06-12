# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/PredictableRandCheck.cpp

## Purpose
Implements a simple check that warns on calls to zero-argument global `::rand`.

## Important APIs/Data Structures
The matcher binds `callExpr(callee(functionDecl(namedDecl(hasName("::rand")), parameterCountIs(0))))` as `randomGenerator`.

## Control Flow
`registerMatchers` installs the call matcher. `check` emits `rand() has limited randomness`, adding a C++-specific suggestion to use the C++11 random library when `LangOpts.CPlusPlus` is set.

## Dependencies
Uses clang AST matchers and language options.

## Integration Points
Registered as `misc-predictable-rand`.

## Risks
Only the global zero-argument function is matched. Project-specific wrappers or namespace aliases are outside scope.

## Test/Build Signals
Tests should cover C and C++ diagnostic text, nonzero-argument functions named rand, and unrelated member functions.
