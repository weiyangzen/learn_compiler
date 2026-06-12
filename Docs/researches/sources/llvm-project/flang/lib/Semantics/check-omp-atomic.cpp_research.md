# Research: sources/llvm-project/flang/lib/Semantics/check-omp-atomic.cpp

## Purpose

`check-omp-atomic.cpp` implements semantic checks for OpenMP `ATOMIC` constructs in Flang. It validates read, write, update, capture, compare, and compare-capture forms; checks atomic variable type, rank, pointer, and storage-overlap constraints; classifies structured-block statements; and writes an `OpenMPAtomicConstruct::Analysis` payload back into the parse tree for later lowering.

## Important APIs/Data Structures

- `OmpStructureChecker::Enter/Leave(const parser::OpenMPAtomicConstruct &)` manage directive context and dispatch checks based on the atomic kind.
- `AtomicAnalysis` builds `parser::OpenMPAtomicConstruct::Analysis`, storing the atomic expression, optional condition, and up to two classified operations.
- `AnalyzedCondStmt` captures a conditional statement's condition plus true/false action statements.
- `GetEvaluateAssignment()` extracts `evaluate::Assignment` from assignment and pointer-assignment action statements.
- `AnalyzeConditionalStmt()` recognizes single-line `IF` statements and simple `IF` constructs used by compare forms.
- `CheckAtomicVariable()` and `CheckAtomicType()` enforce scalar, intrinsic/logical/numeric, pointer, polymorphism, allocatable, and length-parameter constraints.
- `CheckAtomicUpdateAssignmentRhs()` recognizes valid update operators and intrinsic shapes.
- `ReassocRewriter` attempts associative rewrites so valid atomic update expressions can be recognized after expression normalization.
- `MinMaxRewriter` rewrites multi-argument `min`/`max` update expressions to avoid optional-argument presence tests inside atomic lowering.

## Control Flow

At atomic construct entry, the checker initializes the OpenMP directive context, checks exclusivity among read/update/write clauses and memory-order clauses, determines the construct kind, and dispatches to `CheckAtomicRead()`, `CheckAtomicWrite()`, or `CheckAtomicUpdate()`.

Read and write forms require a single innermost executable statement and validate assignment direction. Update forms split into update-only, update-capture, conditional update, and conditional update-capture based on `COMPARE` and `CAPTURE` clauses. Update-capture classifies two statements as update versus capture using assignment shape and whether the capture reads the update target. Conditional forms analyze accepted `IF` patterns, optional precomputed condition assignments, and pointer-assignment cases involving `ASSOCIATED`.

After successful classification, each path populates `x.analysis` with operation bits such as `Read`, `Write`, `Update`, `IfTrue`, and `IfFalse`. During assignment insertion, `AtomicAnalysis` may apply post-semantic rewrites to update RHS expressions before storing them.

## Dependencies

- Includes `check-omp-structure.h`, so all methods are part of `OmpStructureChecker`.
- Uses parser OpenMP utilities for action statement extraction and clause parsing.
- Uses evaluator expression, matching, rewrite, and storage-overlap utilities.
- Uses semantic OpenMP utilities, symbol utilities, and type predicates.
- Uses LLVM OpenMP enums and helper sets from `llvm/Frontend/OpenMP/OMP.h`.
- Uses LLVM helpers such as `ArrayRef`, `STLExtras`, and `llvm_unreachable`.

## Integration Points

The checker is both diagnostic and transformational. It relies on typed assignments created by earlier semantic analysis, then stores normalized atomic analysis for downstream lowering. It participates in the shared OpenMP directive context stack and clause validation. It also respects language options such as `AssociativeMath` when deciding whether floating-point reassociation is allowed.

## Risks

- Statement classification is intentionally pattern-based; unsupported but semantically equivalent code shapes may be rejected.
- `IsMaybeAtomicWrite()` ignores function calls when checking storage overlap, which can admit ambiguous cases that later stages must handle carefully.
- Associative rewrites for floating point are gated by `AssociativeMath`; changing this option affects which update expressions are accepted.
- The code assumes `typedAssignment` is populated for valid assignments; earlier semantic errors can lead to skipped checks rather than duplicate diagnostics.
- Several compare/capture forms share classification logic, making pointer-assignment versus non-pointer-assignment consistency important.

## Test/Build Signals

Tests should cover all atomic kinds, clause exclusivity, invalid memory-order combinations, scalar/type/pointer restrictions, read/write/update statement counts, valid and invalid update operators, min/max rewrites, capture ordering ambiguity, compare conditions with relational and `ASSOCIATED` forms, pointer-assignment consistency, and diagnostics for overlapping storage. Lowering tests should verify that `OpenMPAtomicConstruct::Analysis` is populated as expected for accepted forms.
