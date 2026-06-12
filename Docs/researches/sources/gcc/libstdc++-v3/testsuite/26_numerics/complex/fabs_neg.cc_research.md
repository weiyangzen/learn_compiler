# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/complex/fabs_neg.cc

## Purpose
Negative or debug-mode coverage that verifies libstdc++ rejects invalid usage patterns, non-
partitioned ranges, or non-representable operations through compile-time diagnostics or runtime
assertions.

## Important APIs/Data Structures
Primary standard-library surface: `std::complex`.
Entry/test functions present: `test_pr120235`.
Direct header dependencies declared in the file: `<complex>`.

## Control Flow
The file is compile-only and relies on successful parsing/instantiation rather than a runtime
driver.
Failure behavior is part of the contract here: the test intentionally expects a diagnostic,
assertion, or warning when the library accepts an invalid call pattern or missing precondition.

## Dependencies
Standard headers in play: `<complex>`.
DejaGnu directives constrain how the test is consumed: `dg-do compile`; `dg-error "no matching
function" "" { target c++98_only`; `dg-warning "deprecated: use 'std::abs'" "" { target c++11`; `dg-
prune-output "no type named '__type'"`.

## Integration Points
Targets the debug/assertion instrumentation path in libstdc++, so failures are expected when
contract checks disappear or are not diagnosed in the intended mode.
Interacts with the `std::complex` specialization family and, in several files, with adjacent library
facilities such as tuple-like access, literals, inserters/extractors, and C99 math interop.

## Risks
Because this is a negative/debug test, silent success is a regression: losing the expected assertion
or diagnostic would make the file stop guarding the library precondition it documents.
Complex-number coverage often depends on implementation-defined floating-point behavior, signed-zero
handling, extractor formatting, or C library interop, so platform-specific deviations are a
recurring risk.

## Test/Build Signals
Primary harness mode: compile-only checking.
Build gating and expectations: `dg-error "no matching function" "" { target c++98_only`; `dg-warning
"deprecated: use 'std::abs'" "" { target c++11`.
