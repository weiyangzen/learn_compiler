# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.nonmodifying/alg.fold/ranges.fold_right_last.pass.cpp

## Purpose
This test validates C++23 `std::ranges::fold_right_last`, which uses the last element as the initial accumulator and returns `std::optional`.

## Important APIs/Data Structures
It uses `fold_right_last`, `std::optional`, telemetry wrappers, bidirectional containers, transform views, and math helper functions.

## Control Flow
The `check_*` helpers cover iterator, lvalue range, and rvalue range overloads. Empty ranges expect empty optionals; non-empty ranges expect `distance - 1` invocations and specified move/copy telemetry. Cases include empty vectors, common vectors, transformed string-number ranges, and runtime-only `list`, `deque`, and `set`.

## Dependencies
The file includes `<algorithm>`, `<optional>`, container/ranges/string headers, `test_macros.h`, `test_range.h`, `invocable_with_telemetry.h`, and `maths.h`.

## Integration Points
It complements `ranges.fold_right.pass.cpp` by verifying the no-explicit-init right fold variant and its optional return protocol.

## Risks
Risks include using the first element instead of last, wrong optional empty behavior, incorrect reverse traversal order, and implementation-specific copy/move count regressions.

## Test/Build Signals
The test requires C++23. Runtime and `static_assert(test_case())` both must pass, with runtime-only container checks covering non-constexpr standard containers.
