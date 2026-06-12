# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/complex/proj.cc

## Purpose
Behavioral coverage for `std::complex`, targeting constructor semantics, arithmetic/value
operations, literals, formatting, ABI shape, or standards defect fixes.

## Important APIs/Data Structures
Primary standard-library surface: `std::complex`, `std::proj`.
Entry/test functions present: `test01`, `test02`, `test03`, `main`.
Assertion or feature macros used: `VERIFY`.
Direct header dependencies declared in the file: `<complex>`, `<limits>`, `<testsuite_hooks.h>`.

## Control Flow
Runtime flow is driven from `main`, which dispatches 3 dedicated test helper(s): `test01`, `test02`,
`test03`.
Behavior is validated through 162 `VERIFY` assertion(s), so incorrect values or iterator positions
turn into testsuite failures immediately.

## Dependencies
Standard headers in play: `<complex>`, `<limits>`.
Testsuite-only helpers: `<testsuite_hooks.h>`.
DejaGnu directives constrain how the test is consumed: `dg-do run { target c++11`.

## Integration Points
Uses libstdc++ testsuite support headers `testsuite_hooks.h` for iterator wrappers, assertions, ABI
helpers, or test-only utility types.
Interacts with the `std::complex` specialization family and, in several files, with adjacent library
facilities such as tuple-like access, literals, inserters/extractors, and C99 math interop.

## Risks
Complex-number coverage often depends on implementation-defined floating-point behavior, signed-zero
handling, extractor formatting, or C library interop, so platform-specific deviations are a
recurring risk.

## Test/Build Signals
Primary harness mode: runtime execution.
Build gating and expectations: `dg-do run { target c++11`.
Success is signaled by testsuite `VERIFY` checks staying silent at runtime; any failed predicate
aborts the test binary with a harness-visible failure.
