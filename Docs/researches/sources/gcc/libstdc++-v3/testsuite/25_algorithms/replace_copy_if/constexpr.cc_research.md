# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/replace_copy_if/constexpr.cc

## Purpose
Compile-time coverage for replace_copy_if: the source puts the algorithm into a `constexpr`/`static_assert` path so the library's constant-evaluation support is checked, not just parsing.

## Important APIs/Data Structures
The file's main API surface is the algorithm under test plus `static_assert(test())`; the `test()` function acts as the executable specification for constant-evaluation behavior. `std::array` is the usual backing storage so iterator operations remain constexpr-friendly and easy to compare against literal expected sequences.

## Control Flow
There is no runtime path. A `constexpr test()` function builds a small fixed sequence, invokes the algorithm under test, and returns a boolean that is consumed by `static_assert`, so any failure is a compile-time error.

## Dependencies
Direct includes are <algorithm>, <array>. The source also depends on the GCC testsuite harness named by those headers, such as `testsuite_hooks.h` for `VERIFY`, `testsuite_iterators.h` for iterator wrappers, `testsuite_api.h`/`testsuite_character.h` for explicit-instantiation types, or `testsuite_rvalref.h` for move-focused fixtures.

## Integration Points
The file integrates through the standard GCC testsuite harness and its dg directives (`dg-do compile {target c++20`). Runtime tests report through `VERIFY`, while compile-only cases rely on successful translation or `static_assert`/`#error` behavior.

## Risks
A single `static_assert` path proves only one representative constexpr scenario. It will not catch runtime-only edge cases or alternative iterator/value-type combinations.

## Test/Build Signals
dg directives: `dg-do compile {target c++20`. Compile-time signal: `1` `static_assert` gate(s).
