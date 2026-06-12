# Research: sources/gcc/libstdc++-v3/testsuite/std/concepts/concepts.callable/strictweakorder.cc

## Purpose
Checks `std::strict_weak_order` across the same callable categories used by the relation tests.

## Important APIs/Data Structures
The file targets `std::strict_weak_order` with free functions, member pointers, and functor `F` that only qualifies for some argument/reference combinations.

## Control Flow
A flat list of `static_assert`s encodes the expected positive and negative cases, so any wrong concept composition becomes a compile failure.

## Dependencies
It only includes `<concepts>` and runs as a `c++20` compile test.

## Integration Points
This is the strict-order refinement check layered on top of libstdc++'s relation/equivalence machinery.

## Risks
The test proves syntactic concept satisfaction only, not the semantic ordering laws users rely on at runtime.

## Test/Build Signals
The build signal is whether the unit compiles with every `static_assert` passing.
