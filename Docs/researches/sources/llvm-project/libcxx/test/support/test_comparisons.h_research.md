# Research: sources/llvm-project/libcxx/test/support/test_comparisons.h

## Purpose
Centralizes comparison test helpers for equality, relational operators, and C++20 three-way comparison.

## Important APIs/Data Structures
Important helpers include `testComparisonsComplete`, `testComparisons`, `testComparisonsValues`, `AssertComparisonsAreNoexcept`, `AssertComparisonsReturnBool`, `AssertComparisonsConvertibleToBool`, `testEquality`, and C++20 `AssertOrderAreNoexcept`, `AssertOrderReturn`, `testOrder`, and `testOrderValues`. Fixture types include `LessAndEqComp`, `StrongOrder`, `WeakOrder`, `PartialOrder`, `NonComparable`, `EqualityComparable`, and `ThreeWayComparable`.

## Control Flow
The runtime helpers assert consistency across symmetric comparisons. C++20 order helpers compare `<=>` results against expected ordering categories and then validate the six relational/equality operators.

## Dependencies
Uses `<cassert>`, `<compare>`, `<concepts>`, `<limits>`, `<type_traits>`, `<utility>`, and `test_macros.h`.

## Integration Points
Used across container, pair/tuple, chrono, string, and utility tests to avoid duplicating comparison matrices.

## Risks
The helper assumes expected equality/less/greater/unordered flags are mutually consistent. `PartialOrder` uses integer limits as unordered sentinels, which consuming tests must understand.

## Test/Build Signals
Static assertions validate type properties and concepts. Runtime assertions report semantic mismatches in comparison operators.
