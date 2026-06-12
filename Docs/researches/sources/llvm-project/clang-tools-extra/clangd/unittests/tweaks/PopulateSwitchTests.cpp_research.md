# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/PopulateSwitchTests.cpp

## Purpose
Tests the `PopulateSwitch` tweak that inserts missing `case` labels for enum-valued switch statements.

## Important APIs/data structures
Uses `TWEAK_TEST(PopulateSwitch)`, a local case table with `TestSource`, `ExpectedSource`, and `Context`, plus `apply`.

## Control flow
The single test iterates over structured cases. Each case sets the harness context, invokes the tweak on annotated switch syntax, and compares generated code or the `"unavailable"` sentinel.

## Dependencies
Depends on clang enum/switch ASTs, the tweak test harness, gtest, and source formatting behavior embedded in expected strings.

## Integration points
Exercises selection matching for switches, enum enumerator discovery, existing/default case handling, scoped/unscoped enums, nested contexts, and edit insertion into switch bodies.

## Risks
Switch body formatting and insertion locations are fragile. Semantic changes around dependent values, non-enum conditions, duplicate cases, or incomplete enum information can alter availability.

## Test/build signals
Gtest pass/fail shows whether missing cases are populated exactly and invalid switch selections remain unavailable.
