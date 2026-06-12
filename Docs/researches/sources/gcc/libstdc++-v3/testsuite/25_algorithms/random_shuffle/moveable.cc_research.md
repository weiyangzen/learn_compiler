# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/random_shuffle/moveable.cc

## Purpose
Runtime behavior test for `random_shuffle` with move-sensitive wrapper types and iterator adaptors. It verifies the algorithm works when copies are restricted and object movement matters.

## Important APIs/Data Structures
The central data types are the testsuite iterator wrappers plus move-sensitive elements such as `__gnu_test::rvalstruct`, which force the algorithm to respect move semantics. `test_container<rvalstruct, random_access_iterator_wrapper>` and the deterministic `random_generator` overload let the test check both generic permutation behavior and a known generator-driven permutation.

## Control Flow
`test01()` shuffles a large `rvalstruct` sequence and then sorts it back to prove permutation preservation. `test02()` uses a fixed generator that always returns zero, allowing the file to assert the concrete permutation produced by the current implementation.

## Dependencies
Direct includes are <algorithm>, <testsuite_hooks.h>, <testsuite_iterators.h>, <testsuite_rvalref.h>. The source also depends on the GCC testsuite harness named by those headers, such as `testsuite_hooks.h` for `VERIFY`, `testsuite_iterators.h` for iterator wrappers, `testsuite_api.h`/`testsuite_character.h` for explicit-instantiation types, or `testsuite_rvalref.h` for move-focused fixtures.

## Integration Points
The file integrates through the standard GCC testsuite harness and its dg directives (`dg-do run {target c++11; dg-options "-Wno-deprecated-declarations"; dg-add-options using-deprecated; dg-require-effective-target hosted`). Runtime tests report through `VERIFY`, while compile-only cases rely on successful translation or `static_assert`/`#error` behavior.

## Risks
The move-focused fixtures cover important non-copyable paths, but only for the wrappers chosen by the testsuite; allocator-, exception-, and very-large-range behaviors remain mostly outside scope.

## Test/Build Signals
dg directives: `dg-do run {target c++11; dg-options "-Wno-deprecated-declarations"; dg-add-options using-deprecated; dg-require-effective-target hosted`. Assertion style: `3` `VERIFY` checks from `testsuite_hooks.h`.
