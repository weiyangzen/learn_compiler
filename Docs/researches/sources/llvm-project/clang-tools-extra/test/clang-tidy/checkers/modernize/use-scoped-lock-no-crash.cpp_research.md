# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-scoped-lock-no-crash.cpp

## Purpose
This regression test ensures `modernize-use-scoped-lock` does not crash on the included lock pattern while still reporting expected diagnostics.

## Important APIs/Data Structures
The file includes `<mutex>` and constructs lock-related declarations that previously exposed a stability problem.

## Control Flow
The single check run expects two diagnostics and no fix checks, indicating the main signal is stable analysis rather than a complete rewrite.

## Dependencies
It depends on `<mutex>`, Clang declaration traversal for lock types, and clang-tidy diagnostic emission.

## Integration Points
The test probes robustness of the scoped-lock check around edge-case lock declarations.

## Risks
The guarded risk is an assertion or crash during AST traversal or lock grouping, especially in unusual declaration contexts.

## Test/Build Signals
Passing requires clang-tidy to complete and emit the two expected warnings.
