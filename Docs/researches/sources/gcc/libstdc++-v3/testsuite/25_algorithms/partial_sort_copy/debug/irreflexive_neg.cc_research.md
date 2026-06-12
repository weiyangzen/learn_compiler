# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/partial_sort_copy/debug/irreflexive_neg.cc

## Purpose
This file is a negative or debug-mode test that deliberately triggers an invalid call pattern so the testsuite can verify defensive diagnostics or assertions around the algorithm. The main operations under test are std::partial_sort_copy.

## Important APIs/Data Structures
Algorithm entry points exercised: partial_sort_copy. Local test entry points/helpers: bad_lower, test01.

## Control Flow
Runtime control flow is deliberately short. A helper constructs the invalid state, calls the target algorithm once, and relies on debug-mode instrumentation plus the expected-failure harness to treat rejection as success.

## Dependencies
Direct headers: `<algorithm>`.

## Integration Points
The file integrates with the libstdc++ testsuite through DejaGnu `dg-*` directives and shared `testsuite_*` helpers rather than through broader project build logic.

## Risks
Because this is an expected-failure debug-mode test, it is sensitive to changes in debug instrumentation, assertion text, and whether the harness actually enables debug mode.

## Test/Build Signals
DejaGnu directives: `dg-do run { xfail *-*-* }`; `dg-require-debug-mode ""`. `xfail` and debug-mode directives show that the intended success condition is diagnosis of invalid input, not a silent normal run.
