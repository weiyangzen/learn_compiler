# Research: sources/gcc/libstdc++-v3/testsuite/24_iterators/range_operations/next.cc

## Purpose
This test validates C++20 ranges cursor movement via std::ranges::next across the iterator categories instantiated in the file.

## Important APIs/Data Structures
Key library entry points: std::ranges::next, VERIFY. Standard headers in play: iterator. Testsuite/debug support: testsuite_hooks.h, testsuite_iterators.h. `VERIFY` provides the runtime assertion mechanism used by executable tests.

## Control Flow
The file organizes checks into test01(), test02(), test03(), test04(), test05(). `main` drives the test by calling the local test functions in sequence. The checks usually construct raw arrays or testsuite ranges, invoke the ranges overloads, and compare returned iterators, sentinels, or values against expected positions.

## Dependencies
Direct compile-time dependencies: iterator, testsuite_hooks.h, testsuite_iterators.h. Iterator category coverage depends on `__gnu_test` wrappers from `testsuite_iterators.h`. Runtime pass/fail reporting depends on `testsuite_hooks.h`.

## Integration Points
This file integrates with the GCC testsuite harness through `dg-*` directives embedded in the source comments. The harness is expected to build and execute the binary, so runtime assertions or crashes determine the result. It is gated to C++20 mode because it relies on ranges, concepts, or newer constexpr behavior.

## Risks
Ranges checks are sensitive to iterator/sentinel category modeling; a permissive testsuite wrapper could mask category-specific regressions.

## Test/Build Signals
Harness directives: // { dg-do run { target c++20 } }. Runtime signal density: 83 `VERIFY` checks.
