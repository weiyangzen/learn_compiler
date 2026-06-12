# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/NoRecursionCheck.h

## Purpose
Declares the check that detects recursive call chains through call graph SCC analysis.

## Important APIs/Data Structures
`NoRecursionCheck` derives from `ClangTidyCheck`, overrides matcher registration and `check`, and has private `handleSCC(ArrayRef<CallGraphNode *>)`.

## Control Flow
The implementation registers a TU matcher, builds a call graph in `check`, and delegates cyclic SCC diagnostics to `handleSCC`.

## Dependencies
The header forward-declares `CallGraphNode` and includes clang-tidy base APIs.

## Integration Points
Registered as `misc-no-recursion` in the misc module.

## Risks
The public class is stateless, so performance and precision depend on implementation call graph construction.

## Test/Build Signals
Build should confirm the forward declaration is sufficient. Tests should exercise TU-level analysis.
