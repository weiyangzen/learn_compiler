# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/InefficientAlgorithmCheck.h

## Purpose
Declares the inefficient associative-container algorithm performance check.

## Important APIs/Data Structures
The class has an inline constructor and overrides language support, matcher registration, diagnostics, and source-spelled traversal.

## Control Flow
Implementation owns all matching and fix-it generation.

## Dependencies
Depends on `ClangTidyCheck`.

## Integration Points
Integrated in the performance module and enabled for C++.

## Risks
No options are exposed, so behavior is fixed for all users.

## Test/Build Signals
Build/test signals include C++ gating and traversal behavior for avoiding implicit duplicate matches.
