# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/tweaks/PopulateSwitch.cpp

## Purpose

Provides a quick fix that populates a switch over an enum with missing `case` labels.

## Important APIs and Data Structures

`PopulateSwitch`, nested `ExpectedCase`, `ExpectedCases` as `MapVector<APSInt, ExpectedCase>`, `Switch`, `Body`, `EnumT`, `EnumD`, and `DeclCtx` hold the selected switch and enum coverage state.

## Control Flow

`prepare()` finds a switch from the selection, requires a compound body and non-dependent enum condition, normalizes enumerator values to the enum width/signedness, marks existing cases covered, and rejects defaults, GNU ranges, and unevaluable cases. `apply()` inserts missing case labels plus `break;` before the closing brace.

## Dependencies

Depends on clang AST switch/case/enum nodes, clangd qualification helper `getQualification()`, selection APIs, and clang tooling replacements.

## Integration Points

Registered as a clangd quick fix and contributes source edits for the main file only.

## Risks

Duplicate enumerator values collapse by value, defaults suppress the tweak, and insertion text is intentionally minimal. Complex formatting is left to the client formatter.

## Test and Build Signals

Signals are tweak tests for scoped/unscoped enums, partial coverage, duplicate values, typedefs, defaults, and rejected non-enum or range-case switches.
