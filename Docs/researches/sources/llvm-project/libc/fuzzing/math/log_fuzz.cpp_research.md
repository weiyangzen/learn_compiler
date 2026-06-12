# Research: sources/llvm-project/libc/fuzzing/math/log_fuzz.cpp

## Purpose
Fuzzes LLVM libc `log(double)` against MPFR.

## Important APIs/data structures
Uses `LIBC_NAMESPACE::log`, MPFR `mpfr_t`, and double inputs.

## Control flow
The harness skips NaN, infinity, negative inputs, and negative zero, computes `mpfr_log`, converts to double, and traps if LLVM libc differs.

## Dependencies
Depends on `src/math/log.h`, MPFR wrapper, math predicates, memcpy, and iostream diagnostics.

## Integration points
Registered as `log_fuzz` with MPFR support.

## Risks
Domain error behavior for negative inputs is skipped. Exact equality makes the harness sensitive to rounding and subnormal handling.

## Test/build signals
The fuzzer should trap on accepted inputs where `log` does not match MPFR.
