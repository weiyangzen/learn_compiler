# Research: sources/llvm-project/flang/lib/Evaluate/common.cpp

## Purpose

`common.cpp` implements shared `FoldingContext` utilities for real exception diagnostics and implied-do index state during constant folding.

## Important APIs and Data Structures

- `FoldingContext::RealFlagWarnings()` converts accumulated `RealFlags` into user diagnostics.
- `realFlagWarningContext_` can override the operation name in diagnostics.
- `FoldingContext::StartImpliedDo()` registers an implied-do variable and initial value.
- `FoldingContext::GetImpliedDo()` queries the current compile-time implied-do value.
- `FoldingContext::EndImpliedDo()` removes an implied-do variable after folding the loop body.

## Control Flow

`RealFlagWarnings()` checks overflow, divide-by-zero, invalid-argument, and underflow flags in sequence and emits `FoldingException` usage warnings. Implied-do helpers maintain a map keyed by parser character block; starting an implied-do asserts the name is not already active, querying returns an optional value, and ending erases the entry if it exists.

## Dependencies

The file depends on `flang/Evaluate/common.h` for `FoldingContext` definitions and `flang/Common/idioms.h` for assertions and helper idioms. Diagnostics use parser literal suffixes made available through `Fortran::parser::literals`.

## Integration Points

All constant folding code can call `RealFlagWarnings()` after real or complex arithmetic. Array constructors and implied-do folding use the implied-do state to resolve loop indices as constants. The warning context string is used by intrinsic folding to report messages in terms of calls rather than raw arithmetic operations.

## Risks

Diagnostics must avoid duplicate or misleading warnings when multiple flags are set. The implied-do map assumes proper balanced start/end calls; missing cleanup could leak index values into unrelated folding. Duplicate implied-do names assert rather than recover, so callers must correctly scope nested implied-do constructs.

## Test and Build Signals

Tests should cover folding warnings for overflow, divide by zero, invalid arguments, and underflow, including contextual operation text. Implied-do tests should verify array constructors and nested scopes produce expected constant values and do not leak values after folding.
