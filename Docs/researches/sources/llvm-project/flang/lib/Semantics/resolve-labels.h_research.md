# Research: sources/llvm-project/flang/lib/Semantics/resolve-labels.h

## Purpose

This header exposes the label-validation entry point used by Flang semantic analysis. It defines the contract for checking parsed Fortran statement labels and associated control-flow constraints without exposing the implementation's visitor, target maps, or scope-proxy model.

## Important APIs/data structures

- `ValidateLabels(SemanticsContext &context, const parser::Program &program)` validates labels for a whole parsed program and returns true if label checks pass without fatal semantic errors.
- Forward declarations cover `parser::Program` and `SemanticsContext`.
- The file intentionally declares no label-analysis classes; those remain internal to `resolve-labels.cpp`.

## Control flow

The header has no executable control flow. Callers provide the semantic context and full parser program. The implementation walks the program, gathers label definitions and references, diagnoses invalid labels and construct names, and returns a boolean derived from the context's fatal-error state.

## Dependencies

- Minimal compile-time dependency on parser and semantics namespaces through forward declarations.
- Implementation dependency is wider: parser tree traversal, statement labels, construct names, semantic diagnostics, and language-feature warning gates.

## Integration points

- Used by semantic driver code that validates whole-program label consistency after parsing.
- Reports errors through `SemanticsContext`, so the boolean return complements, rather than replaces, accumulated diagnostics.
- The function operates on `parser::Program`, not `parser::ProgramUnit`, because interleaved internal program units and END labels require whole-program traversal context.

## Risks

- Callers must pass the full parse tree; invoking it on partial program-unit fragments would miss cross-position details in the implementation.
- Because details are hidden, downstream code must not assume anything about the order or grouping of label diagnostics beyond the public success/failure result.
- The semantic context is mutable and accumulates diagnostics; callers need to account for preexisting fatal errors when interpreting a false return.

## Test/build signals

- Header build signal is successful inclusion with only forward-declared `parser::Program` and `SemanticsContext`.
- Behavioral tests should verify that `ValidateLabels` returns false for fatal label errors and true when only permitted warnings are emitted.
- Include-guard coverage is `FORTRAN_SEMANTICS_RESOLVE_LABELS_H_`.
