# Research: sources/llvm-project/libc/src/__support/math/expm1f16.h

## Purpose
This header implements `expm1f16` for `float16` inputs and results. It provides a compact half-precision exponential or exponential-minus-one support body, using float intermediates and shared half-precision range-reduction helpers to meet the much smaller output format.

## Important APIs/Data Structures
- Exported API: `expm1f16(float16 x)` in `LIBC_NAMESPACE_DECL::math`, available under `LIBC_TYPES_HAS_FLOAT16`.
- Bit handling uses `fputil::FPBits<float16>` and casts through `fputil::cast<float16>`.
- Shared data comes from `expxf16_utils.h`, including `ExpRangeReduction`, midpoint-bit tables, and logarithm constants.
- Exception handling uses `FEnvImpl`, `rounding_mode`, and, where present, `fputil::ExceptValues<float16, N>` for hard-to-round inputs.

## Control Flow
The function first classifies raw half bits for zero, tiny inputs, overflow/underflow thresholds, NaNs, infinities, and hand-listed exceptional values. Normal inputs are range-reduced in float precision to a table-scaled high/mid factor and a small residual. A short Sollya-generated polynomial estimates the low factor; the result is multiplied or rearranged for `*m1*` cancellation, then rounded back to `float16` with fenv/errno behavior where required.

## Dependencies
Includes: "include/llvm-libc-macros/float16-macros.h", "src/__support/FPUtil/FEnvImpl.h", "src/__support/FPUtil/FPBits.h", "src/__support/FPUtil/PolyEval.h", "src/__support/FPUtil/cast.h", "src/__support/FPUtil/except_value_utils.h", "src/__support/FPUtil/multiply_add.h", "src/__support/FPUtil/rounding_mode.h", "src/__support/common.h", "src/__support/macros/config.h", "src/__support/macros/optimization.h", "src/__support/math/expxf16_utils.h".
Observed FPUtil calls: `fputil::ExceptValues`, `fputil::FPBits`, `fputil::cast`, `fputil::multiply_add`, `fputil::polyeval`, `fputil::quick_get_round`, `fputil::raise_except_if_required`, `fputil::round_result_slightly_down`, `fputil::round_result_slightly_up`, `fputil::set_errno_if_required`.
Feature notes: compiled only when `_Float16` support is enabled; can omit slower accurate-pass tables or Ziv retry logic; has FMA-specific polynomial/rounding paths.

## Integration Points
This file is used by libc half-precision math entry points. It integrates with the half exponential utility headers rather than the double-precision `EXP2_MID1/EXP2_MID2` tables, and relies on common FPUtil services for bit access, casting, exceptions, and rounding.

## Risks
Half precision has few representable values but many rounding-mode corner cases near overflow, underflow, and `*m1*` cancellation. The raw exception tables are easy to desynchronize from polynomial changes. Build risk is also tied to `float16` feature detection and target FMA macros.

## Test/Build Signals
Testing should include exhaustive half-input sweeps where feasible, all rounding modes, errno/fenv checks for overflow and underflow, NaNs/infinities, signed zeros, and the listed exceptional values. Build jobs must cover targets with and without `LIBC_TYPES_HAS_FLOAT16`.
