# Research: sources/llvm-project/libc/src/__support/mathvec/expf_utils.h

## Purpose
provides the vector lookup helper used by SIMD exponential code to reconstruct `2^(n/64)` scale factors.

## Important APIs/Data Structures
`mathvec::exp_lookup<N>(cpp::simd<uint64_t, N>)` gathers mantissas from `EXP_MANTISSA`, combines them with exponent bits, and bit-casts to `cpp::simd<double, N>`.

- Includes: `"src/__support/CPP/simd.h"`, `"src/__support/FPUtil/FPBits.h"`, `"src/__support/mathvec/common_constants.h"`.
- Visible symbols detected in this file: `exp_lookup`.

## Control Flow
The function masks the low six bits as a table index, gathers mantissas for active lanes, shifts the remaining bits into the double exponent field, ORs mantissa and exponent fields, and returns the reinterpreted double vector.

## Dependencies
It depends on `CPP/simd.h`, `FPBits.h`, and `mathvec/common_constants.h`.

## Integration Points
`mathvec::inline_exp` calls this after range reduction to scale the polynomial approximation back to the original magnitude.

## Risks
Risks include incorrect bit layout assumptions, invalid gather indexes if callers do not supply the expected encoded `u`, and target SIMD gather behavior differences.

## Test/Build Signals
Signals include unit tests for representative encoded exponents, vector exp accuracy tests, and builds over supported SIMD widths.
