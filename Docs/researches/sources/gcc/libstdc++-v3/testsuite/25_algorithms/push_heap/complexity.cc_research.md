# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/push_heap/complexity.cc

## Purpose
Runtime complexity check for `std::push_heap`. It instruments comparisons with `__gnu_test::counter_type` and verifies the observed comparison count stays within a logarithmic bound.

## Important APIs/Data Structures
`__gnu_test::counter_type` is the critical instrumented data type because its static comparison counters let the test observe algorithmic cost directly. `test01()` builds a heap with `std::make_heap`, appends one new element, resets counters, and then calls `std::push_heap` before checking `less_compare_count`.

## Control Flow
`main()` calls `test01()`. That function builds a random vector, forms an initial heap, appends one extra value, resets the instrumentation counters, runs `std::push_heap`, and then checks the logarithmic comparison bound with `VERIFY`.

## Dependencies
Direct includes are <cmath>, <random>, <vector>, <algorithm>, <testsuite_counter_type.h>, <testsuite_hooks.h>. The source also depends on the GCC testsuite harness named by those headers, such as `testsuite_hooks.h` for `VERIFY`, `testsuite_iterators.h` for iterator wrappers, `testsuite_api.h`/`testsuite_character.h` for explicit-instantiation types, or `testsuite_rvalref.h` for move-focused fixtures.

## Integration Points
The file integrates through the standard GCC testsuite harness and its dg directives (`dg-do run {target c++11; dg-require-normal-mode ""; dg-require-cmath ""; dg-require-cstdint ""; dg-require-effective-target random_device`). Runtime tests report through `VERIFY`, while compile-only cases rely on successful translation or `static_assert`/`#error` behavior.

## Risks
The complexity assertion is approximate and tied to `counter_type::less_compare_count`. It does not measure swaps, iterator movement, or worst-case behavior over many distributions.

## Test/Build Signals
dg directives: `dg-do run {target c++11; dg-require-normal-mode ""; dg-require-cmath ""; dg-require-cstdint ""; dg-require-effective-target random_device`. Assertion style: `1` `VERIFY` checks from `testsuite_hooks.h`.
