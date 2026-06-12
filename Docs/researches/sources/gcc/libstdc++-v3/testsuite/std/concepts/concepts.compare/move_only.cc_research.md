# Research: sources/gcc/libstdc++-v3/testsuite/std/concepts/concepts.compare/move_only.cc

## Purpose
Covers P2404R3 as a defect-report treatment by proving move-only types can satisfy comparison concepts with another type.

## Important APIs/Data Structures
It checks `std::equality_comparable_with`, `std::totally_ordered_with`, and `std::three_way_comparable_with` for the local `MoveOnly` type, which defines defaulted self comparison plus cross-type comparison to `int`.

## Control Flow
The file first enforces the upgraded `__cpp_lib_concepts` macro value from `<compare>`, then uses `static_assert`s to require the three comparison concepts for `MoveOnly` and `int`.

## Dependencies
Dependencies are `<concepts>` and `<compare>` only.

## Integration Points
This is a narrow regression check that comparison concept definitions in libstdc++ track the post-P2404 wording even in `c++20` test mode.

## Risks
Only one move-only shape is tested, so different operator arrangements could still expose gaps elsewhere.

## Test/Build Signals
Compile success plus the feature-macro floor of `202207L` is the intended signal.
