# Research: sources/llvm-project/libc/fuzzing/math/log1p_fuzz.cpp

## Purpose
Fuzzes LLVM libc `log1p(double)` against MPFR.

## Important APIs/data structures
Uses `LIBC_NAMESPACE::log1p`, MPFR `mpfr_t`, and double inputs.

## Control flow
The fuzzer skips NaN, infinity, inputs less than `-1`, and negative zero, computes `mpfr_log1p`, converts to double, and traps if results differ.

## Dependencies
Depends on `src/math/log1p.h`, MPFR wrapper, math predicates, memcpy, and iostream diagnostics.

## Integration points
Registered as `log1p_fuzz` with `NEED_MPFR`.

## Risks
The function is precision-sensitive near zero and `-1`; strict equality is intentional but demanding. Out-of-domain inputs are skipped.

## Test/build signals
MPFR-backed fuzzer runs should trap on incorrect accepted `log1p` values.
