# Research: sources/llvm-project/flang/lib/Semantics/check-select-type.cpp

## Purpose
This file implements semantic validation for Fortran `SELECT TYPE` constructs. It checks selector eligibility, validates type guard specifications, rejects incompatible or duplicate type cases, and enforces rules for intrinsic, derived, extensible, polymorphic, and length-parameterized types.

## Important APIs/data structures
`SelectTypeChecker::Enter(const parser::SelectTypeConstruct &)` is the public visitor. It extracts the selector, rejects procedure and assumed-rank selectors, derives the selector dynamic type, and delegates case checking to the local `TypeCaseValues` helper.

`TypeCaseValues` owns the case-analysis state. It stores `SemanticsContext &`, the selector `evaluate::DynamicType`, a list of collected `TypeCase` records, and a `hasErrors_` flag. `TypeCase` wraps a `parser::Statement<parser::TypeGuardStmt>` and an optional guard `evaluate::DynamicType`, with helpers to distinguish `DEFAULT`, `TYPE IS` style `TypeSpec`, and derived type specifications.

## Control flow
`Enter` retrieves the `SELECT TYPE` statement and selector from the construct. If a selector expression exists, it rejects procedure selectors and assumed-rank selectors. If the expression has a type, it obtains the construct's type-case list and creates `TypeCaseValues` to validate it.

`TypeCaseValues::Check()` calls `AddTypeCase()` for each case. Each case records `DEFAULT` immediately or computes a guard dynamic type from a `TypeSpec` or `DerivedTypeSpec`. `PassesChecksOnGuard()` applies rule-specific validation: intrinsic guards require an unlimited polymorphic selector; character guards must have assumed length; derived guards must have assumed LEN parameters, be extensible, and match or extend the selector type unless the selector is unlimited polymorphic. If no guard-level errors occurred, `ReportConflictingTypeCases()` compares each case against earlier cases and emits attached diagnostics for repeated default or type/kind-compatible guard specifications.

## Dependencies
The implementation depends on parser construct tuple layouts, `common::visit`, evaluate dynamic type APIs, type folding support, and semantic type helpers such as `IsProcedure()`, `IsAssumedRank()`, `IsExtensibleType()`, and `evaluate::GetDerivedTypeSpec()`.

## Integration points
The checker is declared in `check-select-type.h` and is invoked during semantic traversal on entering a `SelectTypeConstruct`, after expression analysis has made selector and guard type information available. Diagnostics use `SemanticsContext`, parser source locations, and attached previous-use notes.

## Risks
Conflict detection depends on source order comparisons using `stmt.source.begin()`, so source locations must be stable and meaningful. `TypeCase::SetGuardType()` dereferences the optional guard type for non-default guards, so callers must only construct non-default `TypeCase` objects after successful guard type extraction. The derived-type checks are tightly coupled to Fortran 2023 constraints; future standard changes could require subtle rule updates.

## Test/build signals
Tests should cover procedure selectors, assumed-rank selectors, intrinsic type guards with non-unlimited-polymorphic selectors, character guards without assumed length, derived guards with explicit LEN parameters, non-extensible sequence or bind types, guards that do not extend the selector type, duplicate defaults, duplicate intrinsic type/kind cases, and duplicate derived type/kind cases. Build signals include successful compilation against evaluate type APIs and parser type-guard structures.
