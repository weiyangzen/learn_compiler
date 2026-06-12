# Research: sources/llvm-project/libc/src/__support/math/fmul.h

## Purpose
`sources/llvm-project/libc/src/__support/math/fmul.h` implements `math::fmul(double x, double y)`, returning a correctly rounded `float` product from two `double` inputs. It is more than a thin wrapper on FMA-capable targets because it handles sticky-bit propagation, NaN payload narrowing, infinities, zero products, overflow, underflow, `errno`, and floating-point exceptions.

## Important APIs/Data Structures
- Exported API: `LIBC_INLINE LIBC_CONSTEXPR float fmul(double x, double y)`.
- Uses `fputil::generic::mul<float>` as the fallback implementation when `LIBC_TARGET_CPU_HAS_FMA_DOUBLE` is unavailable.
- Uses `fputil::DoubleDouble` from `exact_mult`, `fputil::FPBits<double>`, `fputil::FPBits<float>`, `Sign`, and storage typedefs to inspect and construct IEEE-754 values.
- Uses `fputil::set_errno_if_required` and `fputil::raise_except_if_required` with `EDOM`, `ERANGE`, `FE_INVALID`, and `FE_UNDERFLOW`.

## Control Flow
The function first selects an implementation at compile time. Without double FMA support it delegates to the generic narrowing multiply. With FMA support it computes an exact double-double product, derives the result sign from operand signs, and adjusts the high part when low-part information must be folded into sticky bits before the double-to-float cast. If the cast lands on a normal finite float, it returns immediately. Otherwise it walks exceptional cases: NaN propagation and signaling invalid, infinity times zero as domain error/invalid NaN, infinity results with the computed sign, overflow to signed infinity, signed zero products, and finite underflow with `FE_UNDERFLOW`.

## Dependencies
This header depends on `hdr/errno_macros.h`, `hdr/fenv_macros.h`, `src/__support/FPUtil/double_double.h`, `src/__support/FPUtil/generic/mul.h`, and `src/__support/macros/config.h`. The algorithm relies on FPUtil bit wrappers and double-double arithmetic for target-specific accurate narrowing while keeping a generic path for targets lacking FMA.

## Integration Points
`fmul.h` is the implementation hook for the LLVM libc `fmul` family member that narrows a double product to float. It integrates with libc configuration macros for namespace/inline control and with target feature macros for choosing the FMA-specialized path. It also integrates with libc math exception policy through FPUtil helpers, so callers see the expected C math side effects when the build enables them.

## Risks
Correctness is sensitive to sticky-bit propagation and to preserving NaN payload/sign behavior when narrowing from double to float. Target feature detection is a risk: the FMA path assumes `exact_mult` has the properties described in the comments, while the non-FMA path must remain available for rounding-mode correctness. Exceptional paths combine result classification, `errno`, and floating-point exceptions, so tests need to cover infinity times zero, overflow, underflow, signed zero, quiet NaNs, and signaling NaNs.

## Test/Build Signals
A useful build signal is successful inclusion and compilation both with and without `LIBC_TARGET_CPU_HAS_FMA_DOUBLE`. Runtime tests should compare against high-precision or MPFR-style references across rounding modes, especially hard-to-round products, subnormal results, overflow, zero signs, infinities, and NaN payload propagation. Exception tests should verify `FE_INVALID`, `FE_UNDERFLOW`, and `errno` behavior when those features are enabled.
