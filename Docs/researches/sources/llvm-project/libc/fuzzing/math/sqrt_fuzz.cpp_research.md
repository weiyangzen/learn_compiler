# Research: sources/llvm-project/libc/fuzzing/math/sqrt_fuzz.cpp

## Purpose
Fuzzes the generic LLVM libc `fputil::sqrt<double>` implementation against MPFR.

## Important APIs/data structures
Uses `LIBC_NAMESPACE::fputil::sqrt<double>`, MPFR `mpfr_t`, and double inputs.

## Control flow
The fuzzer skips NaN, infinity, negative inputs, and negative zero, computes MPFR square root, converts to double, and traps on mismatch.

## Dependencies
Depends on `src/__support/FPUtil/generic/sqrt.h`, MPFR wrapper, math predicates, memcpy, and iostream diagnostics.

## Integration points
Registered as `sqrt_fuzz`, depending on the generic sqrt support target rather than the public `src/math/sqrt` wrapper.

## Risks
This tests the generic helper directly, so wrapper-level behavior is outside this file. Domain error and special values are filtered.

## Test/build signals
The fuzzer traps when the generic double square-root helper differs from MPFR on accepted inputs.
