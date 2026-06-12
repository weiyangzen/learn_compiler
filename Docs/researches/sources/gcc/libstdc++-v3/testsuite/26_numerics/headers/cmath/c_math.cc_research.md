# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/headers/cmath/c_math.cc

## Purpose
Header conformance coverage that checks overload visibility, namespace exposure, deprecation state,
linkage, or defect-report behavior for the C/C++ numeric headers under the requested language mode.

## Important APIs/Data Structures
Primary standard-library surface: `std::pow`, `std::modf`.
Entry/test functions present: `test01`, `test02`, `test03`, `test04`, `main`.
Assertion or feature macros used: `VERIFY`.
Direct header dependencies declared in the file: `<cmath>`, `<testsuite_hooks.h>`.

## Control Flow
Runtime flow is driven from `main`, which dispatches 4 dedicated test helper(s): `test01`, `test02`,
`test03`, `test04`.
Behavior is validated through 1 `VERIFY` assertion(s), so incorrect values or iterator positions
turn into testsuite failures immediately.

## Dependencies
Standard headers in play: `<cmath>`.
Testsuite-only helpers: `<testsuite_hooks.h>`.

## Integration Points
Uses libstdc++ testsuite support headers `testsuite_hooks.h` for iterator wrappers, assertions, ABI
helpers, or test-only utility types.

## Risks
The main regression risk is accidental broadening or narrowing of the tested overload set, which
this file catches through small but targeted inputs and compile-mode constraints.

## Test/Build Signals
Success is signaled by testsuite `VERIFY` checks staying silent at runtime; any failed predicate
aborts the test binary with a harness-visible failure.
