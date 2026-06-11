# Research: sources/llvm-project/llvm/lib/FileCheck/FileCheckImpl.h

Source group: `group-006340-c737be609342`
Grouped report: `Docs/researches/groups/group-006340-c737be609342_research.md`

## `sources/llvm-project/llvm/lib/FileCheck/FileCheckImpl.h`
- Private FileCheck interface used to separate public API from implementation and expose testable internals via `LLVM_ABI_FOR_TEST`.
- Declares the numeric-expression model: `ExpressionFormat`, `ExpressionAST` hierarchy, `Expression`, `NumericVariable`, `NumericVariableUse`, `BinaryOperation`, and function-pointer-based binary op dispatch `binop_eval_t`.
- Declares substitution/context machinery: `Substitution`, `StringSubstitution`, `NumericSubstitution`, and `FileCheckPatternContext`, which owns live variable tables plus lifetime storage for numeric vars and substitutions.
- Declares diagnostic/error carrier types: `OverflowError`, `UndefVarError`, `ErrorDiagnostic`, `NotFoundError`, `ErrorReported`. These are central to the implementation’s “return `Error` / `Expected` instead of throwing” design.
- Declares `Pattern` parsing/matching helpers and `FileCheckString` sequencing helpers for DAG/NOT/NEXT/SAME behavior. The header makes clear that matching mutates shared context while parsing stores per-pattern capture metadata.
- Study note: ownership is intentionally split between per-pattern raw pointers and context-owned `unique_ptr` containers. That design minimizes copying but means correctness depends on context lifetime and on parse-time registration of variables/substitutions.
