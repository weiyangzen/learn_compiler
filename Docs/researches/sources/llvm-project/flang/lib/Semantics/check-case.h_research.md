# Research: sources/llvm-project/flang/lib/Semantics/check-case.h

## Purpose

Declares the semantic checker for Fortran `SELECT CASE` constructs. The checker validates case selector type constraints, constant case values, allowed logical ranges, and disjointness of case alternatives in the implementation file.

## Important APIs/data structures

- `CaseChecker` derives virtually from `BaseChecker`, matching the semantic visitor framework used by Flang.
- `CaseChecker::Enter(const parser::CaseConstruct &)` is the only public visitor hook declared here.
- `SemanticsContext &context_` stores access to diagnostics, folding context, and enabled language features.

## Control flow

The header only declares the visitor hook. During parse-tree walking, entering a `parser::CaseConstruct` invokes the implementation that inspects the `SELECT CASE` expression and all case alternatives.

## Dependencies

The header includes `flang/Semantics/semantics.h` for `BaseChecker` and `SemanticsContext`, and forward-declares `parser::CaseConstruct`.

## Integration points

`CaseChecker` is integrated into the broader semantic pass as a `BaseChecker` visitor. It relies on expression analysis having already attached typed expressions to parse-tree nodes so the implementation can fold and compare case values.

## Risks

The API is intentionally small, so most risk is in correct visitor registration. If the checker is not included in the semantic walk, invalid overlapping case ranges or invalid selector types will not be diagnosed.

## Test/build signals

Build signals are successful inclusion by the semantic checker registry and linkage to `check-case.cpp`. Behavioral tests should cover invalid selector types, nonconstant case values, logical ranges, empty ranges, overflow warnings, and conflicting cases.
