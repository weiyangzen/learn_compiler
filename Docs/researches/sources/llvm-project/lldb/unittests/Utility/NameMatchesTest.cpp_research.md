# Research: sources/llvm-project/lldb/unittests/Utility/NameMatchesTest.cpp

## Purpose
Tests LLDB name matching modes against simple string inputs.

## Important APIs/Data Structures
Uses `NameMatches` and `NameMatch` enum modes: `Ignore`, `Equals`, `Contains`, `StartsWith`, `EndsWith`, and `RegularExpression`.

## Control Flow
Each test calls `NameMatches` with positive and negative cases. Empty string behavior is explicit for contains/starts/ends. Regex tests cover simple substring regex, character classes, empty regex rejection, failed matches, and a literal-looking `^a` case that does not match the string `^a` under regex semantics.

## Dependencies
Depends on `lldb/Utility/NameMatches.h` and GTest.

## Integration Points
Used by process matching, symbol/name lookups, breakpoint filters, and other LLDB selection logic.

## Risks
Empty pattern behavior differs by mode. Regex matching is not literal matching, which affects user-facing filters.

## Test/Build Signals
Included in `UtilityTests`; failures mean name matching semantics changed.
