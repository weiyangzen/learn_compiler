# Research: sources/llvm-project/libclc/clc/include/clc/math/math.h

## Purpose
This math header declares the `math` builtin family. It configures `__CLC_FUNCTION` and expands gentype templates so scalar and vector overloads are visible to OpenCL C users.

## Important APIs/Data Structures
- Important macro definitions or required macro names include `__CLC_MATH_MATH_H__`, `SNAN`, `QNAN`, `NINF`, `NNOR`, `NSUB`, `NZER`, `PZER`, `PSUB`, `PNOR`, `PINF`, `__CLC_FAST_FMA_F16`, `__CLC_FAST_FMA_F32`, `__CLC_FAST_FMA_F64`.
- The main symbol vocabulary is `__CLC_MATH_MATH_H__`, `__CLC_FAST_FMA_F16`, `__CLC_FAST_FMA_F32`, `__CLC_FAST_FMA_F64`, `_CLC_MATH_MATH_H__`, `_CLC_FAST_FMA_F16`, `_CLC_FAST_FMA_F32`, `_CLC_FAST_FMA_F64`, `clc_as_type`, `clc_subnormal_config`.
- Direct include dependencies are `clc/clc_as_type.h`, `clc/clcfunc.h`, `clc/math/clc_subnormal_config.h`.

## Control Flow
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.

## Dependencies
- It directly includes `clc/clc_as_type.h`, `clc/clcfunc.h`, `clc/math/clc_subnormal_config.h`.
- It depends on libclc internal attributes such as `_CLC_DECL`, `_CLC_DEF`, `_CLC_OVERLOAD`, type aliases, and address-space qualifiers supplied by surrounding headers.
- Half-precision declarations are gated by `cl_khr_fp16` or related `__CLC_FPSIZE == 16` expansion.
- Double-precision declarations are gated by `cl_khr_fp64` or related `__CLC_FPSIZE == 64` expansion.

## Integration Points
- Math integration is through public libclc math headers and matching `lib/generic/math` or target-specific implementation fragments.

## Risks
- Half-precision feature gating can accidentally expose unsupported overloads or miss required conversions.
- Double-precision gating must match target extension support or kernels may compile with unavailable APIs.
- Math builtins are sensitive to NaN, infinity, signed-zero, subnormal, rounding, and approximate-versus-correctly-rounded behavior.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Tests should cover scalar and vector widths, extension-gated fp16/fp64 paths where present, and edge cases for NaN, infinities, signed zero, and subnormals.
