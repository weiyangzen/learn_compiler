# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/vector/bool/cmp_c++20.cc

## Purpose
This test provides vector<bool> specialization behavior for std::vector<bool> within the libstdc++ testsuite. It is compile-focused and exists to ensure declarations, overloads, ABI-sensitive traits, or diagnostics remain stable at build time.

## Important APIs and Data Structures
Key surfaces: `std::vector<bool>`, `VERIFY`, `static_assert`, `<testsuite_hooks.h>`, `test01`, `test05`. Representative compile-time predicates: `std::totally_ordered<std::vector<bool>>`; `std::three_way_comparable<std::vector<bool>, std::strong_ordering>`; `std::same_as<decltype(c.begin() <=> c.begin()), std::strong_ordering>`. Named routines and test drivers include `test01`, `test05`.

## Control Flow
The file is organized around helper routines such as test01, test05. Runtime validation is driven by 18 `VERIFY` checks that compare container state, iterator behavior, allocator state, or formatted output against expected results. It also contains 5 `static_assert` checks, so part of the control flow is compile-time only.

## Dependencies
Direct headers: `<vector>`, `<testsuite_hooks.h>`. Testsuite support comes from `<testsuite_hooks.h>`, which supply assertion macros, custom iterators, allocator models, or debug instrumentation. Build behavior is constrained by DejaGnu directives such as `{ dg-do compile { target c++20 } }`.

## Integration Points
The test integrates with the GCC DejaGnu harness as one leaf case for std::vector<bool>.

## Risks
The `vector<bool>` specialization uses proxy references and packed storage, making iterator, reference, and formatting behavior more fragile than ordinary vectors. The file also guards standard-version feature drift: enabling or disabling an API under the wrong language mode would break this check.

## Test/Build Signals
Primary signal: `compile` test driven by DejaGnu. Language mode requirements include `c++20`. Compile-time assertions provide an additional pass/fail channel before execution starts. Runtime pass/fail status is expressed through `VERIFY` from the testsuite harness.
