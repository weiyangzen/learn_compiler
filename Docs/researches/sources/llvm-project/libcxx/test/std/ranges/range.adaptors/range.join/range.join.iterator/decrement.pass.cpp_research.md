# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.join/range.join.iterator/decrement.pass.cpp

## Purpose
Tests pre/post decrement for bidirectional `join_view::iterator` and the constraints that disable it.

## Important APIs/Data Structures
Defines `CanPreDecrement`, `CanPostDecrement`, and `noDecrementTest`; uses bidirectional/common helper ranges and empty-child cases from `types.h`.

## Control Flow
The test decrements from end and middle positions, crosses inner-range boundaries, skips empty inner ranges, validates return types, and then rejects decrement for prvalue inner references, non-bidirectional outer ranges, non-bidirectional inner ranges, and non-common inner ranges. It also covers LWG3791 with moved vector inners.

## Dependencies
Depends on `<ranges>`, `<array>`, `<vector>`, `<algorithm>`, `<type_traits>`, and local `../types.h`.

## Integration Points
Integrates reverse traversal with the nested iterator state machine.

## Risks
Risks include off-by-one errors at inner boundaries, inability to step back from end, or enabling decrement without common bidirectional inner ranges.

## Test/Build Signals
Unsupported before C++20; runtime and constexpr assertions validate behavior, with a GCC constexpr workaround noted.
