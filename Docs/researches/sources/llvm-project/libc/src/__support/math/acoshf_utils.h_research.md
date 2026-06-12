# Research: sources/llvm-project/libc/src/__support/math/acoshf_utils.h

## Purpose
`acoshf_utils.h` provides `acoshf_internal::log_eval(double)`, a logarithm approximation tuned for float-result math functions. It is shared by inverse hyperbolic float and float16 implementations.

## Important APIs/Data Structures
The exported helper is `LIBC_INLINE LIBC_CONSTEXPR double log_eval(double x)`. In small-table skip-accurate mode it uses a direct normalized-mantissa polynomial for `log(1 + dx)`. Otherwise it uses `R_LOG`, `C_LOG`, and `LOG_R` from `acosh_float_constants.h` plus a degree-6 minimax polynomial on a narrow reduced interval.

## Control Flow
`log_eval` decomposes `x` into exponent and mantissa with `FPBits<double>`. The accurate path selects a 6-bit table index from the mantissa, computes an exponent contribution, performs exact range reduction using FMA or the `C_LOG` compensation table, evaluates the polynomial, and combines the terms. The small-table path normalizes to `1 + dx`, evaluates a broader polynomial, and adds `ex * log(2)`.

## Dependencies
It depends on `acosh_float_constants.h`, `FPBits`, `PolyEval`, `multiply_add`, attributes/config, and optimization macros. The accurate path conditionally depends on `LIBC_TARGET_CPU_HAS_FMA_DOUBLE` behavior.

## Integration Points
The CMake target is `acoshf_utils`. Consumers include `acoshf`, `acoshf16`, `asinhf`, and `asinhf16`. This helper is a local substitute for a general double log in float math kernels.

## Risks
The function assumes positive normal-ish inputs from its callers; it does not perform full public `log` domain handling. Table indexing, FMA exactness, and polynomial coefficients are precision-sensitive. Small-table mode trades accuracy margin for configuration size.

## Test/Build Signals
Build both accurate and `LIBC_MATH_HAS_SMALL_TABLES` configurations. Runtime signals are accuracy of all downstream hyperbolic functions, especially near table bucket boundaries, powers of two, and large values where callers approximate with `log(2x)`.
