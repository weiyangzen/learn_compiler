# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/FunctionSizeCheck.h

## Purpose
Declares the clang-tidy check that enforces recommended function size and complexity thresholds.

## Important APIs/Data Structures
`FunctionSizeCheck` derives from `ClangTidyCheck` and stores optional unsigned thresholds for lines, statements, branches, parameters, nesting, and variables. It also stores `CountMemberInitAsStmt`. Static constexpr defaults make most thresholds disabled except `StatementThreshold`, which defaults to 800, and member initializers, which default to counted.

## Control Flow
The constructor reads options. `registerMatchers` selects functions, and `check` performs metric analysis and diagnostics in the implementation.

## Dependencies
Depends on `../ClangTidyCheck.h` and `std::optional` through transitive or included declarations.

## Integration Points
Implemented in `FunctionSizeCheck.cpp`; instantiated by clang-tidy's readability module. Option names in the header comments match stored fields.

## Risks
Optional threshold semantics depend on clang-tidy option parsing of disabled values. Any new metric requires both a new stored option and visitor support.

## Test/Build Signals
Build verifies class shape and defaults. Tests should check each default and explicit threshold, including disabled thresholds.
