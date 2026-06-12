# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UncheckedOptionalAccessCheck.cpp

## Purpose
Implements a dataflow-backed check for unguarded access to optional-like values.

## Important APIs/data structures
Uses `UncheckedOptionalAccessModel`, `UncheckedOptionalAccessDiagnoser`, `UncheckedOptionalAccessDiagnostic`, and `dataflow::diagnoseFunction` with model options from the header.

## Control flow
`registerMatchers()` first filters functions and constructor initializers that contain optional member/operator calls, skipping lambda call operators. `check()` avoids uncompilable TUs and templated functions, runs the dataflow diagnoser, and emits one diagnostic per returned range.

## Dependencies
Depends on clang dataflow analysis, optional access model matchers, `ASTContext`, `SourceLocation`, `SmallVector`, and LLVM error handling.

## Integration points
The file is the implementation for `UncheckedOptionalAccessCheck.h`; it integrates with clang-tidy's match callback but delegates semantic reasoning to clang analysis.

## Risks
Templated functions and lambdas are skipped, dataflow failures are consumed silently, and diagnostics are only as precise as the optional model's path-sensitive assumptions.

## Test/build signals
Tests should include guarded and unguarded `std::optional`/`absl::optional` access, constructor initializers, model options, templates, lambdas, and uncompilable-code suppression.
