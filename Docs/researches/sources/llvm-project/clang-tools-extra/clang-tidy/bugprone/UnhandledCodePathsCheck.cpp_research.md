# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UnhandledCodePathsCheck.cpp

## Purpose
Implements diagnostics for switch statements and optional else-if chains that do not explicitly cover all code paths.

## Important APIs/data structures
Uses option `WarnOnMissingElse`, helpers `countCaseLabels`, `twoPow`, `getNumberOfPossibleValues`, and member helpers for switch handling.

## Control flow
Matchers bind non-enum integer/bit-field switches and, when enabled, else-if nodes without final else. `check()` dispatches to missing-else, switch-with-default, switch-without-default, or label-less switch handling and emits degenerate or uncovered-path diagnostics.

## Dependencies
Uses AST matchers, `ASTContext` type sizes, bit-field widths, `SwitchStmt` linked case lists, and standard numeric limits.

## Integration points
Implements the class declared in `UnhandledCodePathsCheck.h`; module registration is outside the listed source set.

## Risks
Large integer domains saturate to `size_t` max, enum switches are intentionally excluded because compiler warnings cover them, and `WarnOnMissingElse` can be noisy.

## Test/build signals
Tests should cover bool/integer/bit-field switches, default-only switches, single-case switches, enum exclusion, empty switches, and the missing-else option.
