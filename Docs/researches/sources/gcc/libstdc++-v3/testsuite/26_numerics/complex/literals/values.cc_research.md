# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/complex/literals/values.cc

## Purpose
Behavioral coverage for `std::complex`, targeting constructor semantics, arithmetic/value
operations, literals, formatting, ABI shape, or standards defect fixes.

## Important APIs/Data Structures
Primary standard-library surface: `std::complex`.
Entry/test functions present: `test02`, `main`.
Assertion or feature macros used: `VERIFY`.
Direct header dependencies declared in the file: `<complex>`, `<testsuite_hooks.h>`.

## Control Flow
Runtime flow is driven from `main`, which dispatches 1 dedicated test helper(s): `test02`.
Behavior is validated through 6 `VERIFY` assertion(s), so incorrect values or iterator positions
turn into testsuite failures immediately.

## Dependencies
Standard headers in play: `<complex>`.
Testsuite-only helpers: `<testsuite_hooks.h>`.
DejaGnu directives constrain how the test is consumed: `dg-options "-Wno-pedantic"`; `dg-do run {
target c++14`.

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
Build gating and expectations: `dg-options "-Wno-pedantic"`; `dg-do run { target c++14`.
Success is signaled by testsuite `VERIFY` checks staying silent at runtime; any failed predicate
aborts the test binary with a harness-visible failure.
