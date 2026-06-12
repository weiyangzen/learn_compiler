# Research: sources/llvm-project/flang/lib/Semantics/assignment.cpp

## Purpose
`assignment.cpp` implements semantic checks for intrinsic and defined assignment, pointer assignment, pure-procedure copyability restrictions, and WHERE construct shape consistency.

## Important APIs/data structures
The internal `AssignmentContext` owns a `SemanticsContext`, `whereDepth_`, and `whereExtents_`. It exposes `Analyze` overloads for `parser::AssignmentStmt` and `parser::PointerAssignmentStmt`, `PushWhereContext`, and `PopWhereContext`.

The public checker is `AssignmentChecker`, declared in `assignment.h`, which forwards parse-tree visitor `Enter`/`Leave` callbacks to `AssignmentContext`. The exported helper `CheckCopyabilityInPureScope` checks C1594 pointer-component copying restrictions in pure subprograms.

## Control flow
For assignment statements, `Analyze` retrieves the resolved `evaluate::Assignment`, establishes definability flags, detects defined assignment, handles whole allocatable LHS cases, and calls `WhyNotDefinable`. Non-defined assignments also check pure-scope RHS copyability. In WHERE contexts, it validates that the LHS shape matches the accumulated mask/assignment shape.

Pointer assignment analysis asserts it is not inside a WHERE context, sets the folding message location, and delegates to `CheckPointerAssignment`. WHERE and masked ELSEWHERE entries call `PushWhereContext`, which checks mask shape and increments depth; matching leaves call `PopWhereContext`.

## Dependencies
The file depends on `definable.h`, `pointer-assignment.h`, evaluate expression/fold/tools APIs, parser messages and parse tree, semantic expression and symbol APIs, and common utilities such as `common::Indirection` and `restorer`.

## Integration points
`AssignmentChecker` is a `BaseChecker` visitor used by the semantics traversal. It integrates with expression analysis via `GetAssignment`, typed parse-tree expressions, and `evaluate::GetShape`. It shares pure-scope copyability with `check-allocate.cpp`, which reuses `CheckCopyabilityInPureScope` for `SOURCE=`.

## Risks
WHERE shape state is stack-sensitive; missing a leave callback would leave stale extents. Definability behavior depends on correct resolved expression attachment before this checker runs. Pure-scope pointer-component checks rely on `GetPointerComponentDesignatorName` and symbol extraction, so complex expressions or future aliasing rules could require refinement.

## Test/build signals
Tests should cover nondefinable assignment LHS diagnostics, defined assignment exceptions, assignment to polymorphic allocatables in WHERE, pointer assignment diagnostics, pure-procedure pointer-component copying restrictions, and WHERE rank/extent mismatch errors. Build coverage comes from `FortranSemantics`.
