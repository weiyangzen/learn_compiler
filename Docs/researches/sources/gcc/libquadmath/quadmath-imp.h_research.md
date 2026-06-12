# Research: sources/gcc/libquadmath/quadmath-imp.h

## Purpose
Collects libquadmath internal declarations, bit-layout helpers, floating-environment shims, and utility macros shared across the library.

## Important APIs/data structures
- Internal function declarations such as `__quadmath_rem_pio2q`, `__quadmath_kernel_sinq`, `__quadmath_gammaq_r`, `__quadmath_kernel_casinhq`.
- `mul_splitq(__float128 *hi, __float128 *lo, __float128 x, __float128 y)`: fused multiply-add split helper.
- `ieee854_float128`: central union exposing `__float128` as bitfields, `uint64_t` words, and `uint32_t` words.
- Bit-access macros:
  - `GET_FLT128_WORDS64`
  - `SET_FLT128_WORDS64`
  - `GET_FLT128_MSW64`
  - `GET_FLT128_LSW64`
- Classification helpers: `fpclassifyq`, `QUADFP_*`.
- Floating-environment helper `struct rm_ctx` plus `SET_RESTORE_ROUNDF128`, `libc_feholdsetround_ctx`, `libc_feresetround_ctx`.

## Control flow
- Mostly declarative; runtime behavior lives in inline helpers and macros.
- `mul_splitq` computes an exact high/low product split via `fmaq`.
- `math_check_force_underflow*` macros deliberately evaluate tiny intermediates to raise underflow when required.
- FENV wrappers snapshot the environment, adjust rounding only when needed, and restore it through a cleanup attribute when supported.

## Dependencies
- Public `quadmath.h`, generated `config.h`, standard integer/errno/fenv headers.
- Compiler builtins for branch prediction and floating classification.

## Integration points
- Included widely across libquadmath implementation files, including printf and strtod subsystems in this work item.
- Defines the `ieee854_float128` layout consumed directly by `printf_fphex.c`, `mpn2flt128.c`, and NaN/sign handling in other code.

## Risks
- Bitfield layout assumptions are architecture-sensitive; the Mingw `gcc_struct` special cases show this is already a portability hotspot.
- FENV fallbacks silently degrade behavior on platforms lacking proper rounding-control APIs.
- Any change to `ieee854_float128` would ripple across conversion, classification, and formatting code.

## Test/build signals
- Build feature macros around `HAVE_FENV_H`, `HAVE_FESETROUND`, and byte order select materially different code paths.
- Correctness is reflected indirectly through the entire libquadmath test surface, especially conversions and rounding-sensitive functions.
