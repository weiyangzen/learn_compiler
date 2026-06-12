# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/pop_heap/complexity.cc

## Purpose
This file is a direct conformance test for the targeted standard algorithm, checking its observable postconditions with representative data and iterator wrappers. The main operations under test are std::pop_heap, std::make_heap.

## Important APIs/Data Structures
Algorithm entry points exercised: pop_heap, make_heap. Local test entry points/helpers: test01. `VERIFY` from `testsuite_hooks.h` is the main runtime assertion mechanism for postcondition checks.

## Control Flow
The file is organized around helper tests (`test01`) using 1 `VERIFY` assertion to validate results. `main` simply runs the helper cases in sequence, which keeps each scenario isolated and easy to attribute when a failure appears.

## Dependencies
Direct headers: `<cmath>`, `<random>`, `<vector>`, `<algorithm>`, `testsuite_counter_type.h`, `testsuite_hooks.h`. Randomized tests depend on `<random>` for distribution-driven input generation and repeated invariant checking. `testsuite_counter_type.h` contributes instrumented values that count comparisons, allowing this test to enforce complexity-related bounds.

## Integration Points
The file integrates with the libstdc++ testsuite through DejaGnu `dg-*` directives and shared `testsuite_*` helpers rather than through broader project build logic. Counter-based probes tie this file into the shared complexity harness, so it guards asymptotic behavior as well as final heap content.

## Risks
Complexity checks are intentionally coupled to counted comparisons, so legitimate implementation changes near the allowed bound can require careful interpretation.

## Test/Build Signals
DejaGnu directives: `dg-do run { target c++11 }`; `dg-require-normal-mode ""`; `dg-require-cmath ""`; `dg-require-cstdint ""`; `dg-require-effective-target random_device`. Runtime signal: 1 `VERIFY` assertion guards the expected result.
