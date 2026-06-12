# Research: sources/llvm-project/libc/src/__support/math/cos_integer_eval.h

## Purpose
Provides an alternate integer-only `math::cos(double x)` evaluation path.

## Important APIs/Data Structures
Exports `LIBC_INLINE double cos(double x)` and uses `FPBits<double>`, `FPBits::StorageType`, `UInt128`/fraction helpers, `range_reduction` from integer sincos utilities, and `sin_eval`.

## Control Flow
Tiny inputs return 1 or a small polynomial-style correction; finite normal inputs are converted into a fixed/integer representation for range reduction; infinities raise invalid and return NaN, NaNs are propagated/quieted. The final value is produced by calling `sin_eval` with a phase shift (`k + 1`) to represent cosine.

## Dependencies
Depends on `sincos_integer_utils.h`, `CPP/bit.h`, `FEnvImpl`, `FPBits`, `frac128`, config, and optimization macros.

## Integration Points
This is an alternate backend for builds that want integer-only trig evaluation. It shares public function naming with `cos.h`, so build selection must ensure only one backend is active.

## Risks
Risks include fixed-point range reduction for large exponents, phase-shift correctness, special-value fenv behavior, and duplication of `cos` symbol with other headers under wrong build composition.

## Test/Build Signals
Signals include integer-eval trig builds, large-input tests, tiny-input tests, NaN/Inf fenv checks, and comparisons against the regular cos backend.
