# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/unordered_map/erasure.cc

## Purpose
This file is a run-time regression/conformance test for std::unordered_map erasure behavior. It checks that the library surface behaves as expected under c++20, using the testsuite harness as the pass/fail oracle.

## Important APIs/Data Structures
- Primary subject: `std::unordered_map` via <unordered_map>, <string>, <testsuite_hooks.h>.
- Custom helper types declared in the file: `Pred`.
- Key APIs exercised: `erase_if`, `std::erase_if`.

## Control Flow
- State is validated with 4 `VERIFY` checks and 0 compile-time assertion checks.

## Dependencies
- Direct includes: <unordered_map>, <string>, <testsuite_hooks.h>.
- Testsuite helpers: `testsuite_hooks.h` for `VERIFY`.
- Harness/environment requirements: the `no_pch` option set.

## Integration Points
- The test is integrated with GCC's `dg` harness, so pass/fail is determined by runtime success, successful compilation, preprocessing, or expected diagnostics rather than by standalone output.
- Feature-test macros are part of the integration contract, so downstream code can gate behavior on the same library revision signal.

## Risks
- Feature-test macro drift breaks downstream configuration logic even when the runtime implementation still appears to work.

## Test/Build Signals
- Harness mode: `run` under `c++20`.
- Relevant `dg` directives: `// { dg-do run { target c++20 } }`; `// { dg-add-options no_pch }`.
- Signals in the body: 4 `VERIFY`, 0 compile-time assertions, 0 expected-error markers, 0 bogus-diagnostic suppressions.
