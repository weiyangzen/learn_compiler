# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/binary_search/partitioned.cc

## Purpose
This test validates std::binary_search for the specific scenario encoded by `partitioned.cc` in the libstdc++ testsuite.

## Important APIs/Data Structures
Key library entry points: std::binary_search, VERIFY. Locally important types or wrappers: X. Standard headers in play: algorithm, functional. Testsuite/debug support: testsuite_iterators.h, testsuite_hooks.h. `VERIFY` provides the runtime assertion mechanism used by executable tests.

## Control Flow
The file organizes checks into test01(). `main` drives the test by calling the local test functions in sequence. The checks construct minimal inputs, invoke the target algorithm or adaptor operation, and assert on the returned iterator/value relationships.

## Dependencies
Direct compile-time dependencies: algorithm, functional, testsuite_iterators.h, testsuite_hooks.h. Iterator category coverage depends on `__gnu_test` wrappers from `testsuite_iterators.h`. Runtime pass/fail reporting depends on `testsuite_hooks.h`. The intended behavior depends on libstdc++ debug instrumentation being enabled for the test configuration.

## Integration Points
This file integrates with the GCC testsuite harness through `dg-*` directives embedded in the source comments. The harness is expected to build and execute the binary, so runtime assertions or crashes determine the result. Coverage here feeds into the standard algorithm conformance matrix for libstdc++ `<algorithm>` implementations.

## Risks
The file uses compact inputs, so broad behavioral coverage depends on complementary tests elsewhere in the testsuite.

## Test/Build Signals
Harness directives: // { dg-options "-D_GLIBCXX_DEBUG" }; // { dg-do run { target c++11 } }; // { dg-skip-if "" { *-*-* } { "-D_GLIBCXX_PARALLEL" } }. Runtime signal density: 6 `VERIFY` checks.
