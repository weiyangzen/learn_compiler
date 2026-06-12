# Research: sources/llvm-project/flang/lib/Semantics/check-case.cpp

## Purpose

Implements semantic checks for `SELECT CASE`. It validates that the selector is integer, unsigned when enabled, logical, or character; folds case values to constants of the selector type; diagnoses incompatible or nonconstant values; warns on empty ranges and overflows; rejects logical ranges; and detects overlapping cases.

## Important APIs/data structures

- `CaseValues<T>` is the main template that accumulates and validates case ranges for a concrete scalar type.
- `CaseValues<T>::Case` stores the source `CASE` statement and optional lower/upper scalar bounds. A missing lower and upper represents `DEFAULT`.
- `CaseValues<T>::Comparator` orders disjoint ranges by upper/lower bounds and treats `DEFAULT` as a unique range that sorts first.
- `TypeVisitor<CAT>` uses `common::SearchTypes` to instantiate `CaseValues<T>` for the selector category and kind.
- `CaseChecker::Enter(const parser::CaseConstruct &)` is the semantic visitor entry point.

## Control flow

`CaseChecker::Enter` unwraps the select expression, reads its dynamic type, and dispatches by category. Integer, unsigned, and character categories use `SearchTypes`; logical uses the fixed logical kind expected by the implementation. Unsupported categories produce a diagnostic whose text depends on whether unsigned support is enabled.

Within `CaseValues<T>::Check`, each parse-tree case is added by `AddCase`. `ComputeBounds` folds single values and ranges through `GetValue`, which converts to the selector type and verifies round-trip conversion to detect overflow. If no earlier errors occurred, the cases are sorted and adjacent ranges are checked with `AreCasesDisjoint`; conflicts are reported with attached references to previous overlapping cases.

## Dependencies

The file depends on parser parse-tree nodes, evaluate folding/type support, `SemanticsContext` diagnostics, common visitor/template utilities, and semantic `GetExpr` helpers. It uses LLVM raw string output indirectly through `AsFortran` rendering in case diagnostics.

## Integration points

The checker assumes expression analysis has populated `parser::Expr::typedExpr`. It uses `context_.foldingContext()` to fold constants while discarding local folding diagnostics, then emits semantic diagnostics at parse-tree source locations. Its output contributes directly to the main semantic error stream.

## Risks

Overlap detection relies on sorting with a comparator that intentionally does not impose a strict ordering for overlapping ranges; this is appropriate for detection but sensitive to changes. Overflow detection depends on convert-to-selector and convert-back equality. Logical cases use kind 1 directly, so any change in logical kind handling must preserve standard semantics. The conflict reporter is quadratic, but only in error paths.

## Test/build signals

Tests should exercise valid and invalid `SELECT CASE` selectors, case values with wrong type or kind, nonconstant expressions, character kind mismatches, integer conversion overflow, empty ranges, logical range rejection, duplicate `DEFAULT`, and overlapping bounded or unbounded ranges. Build signals are successful compilation against evaluate folding and parser parse-tree APIs.
