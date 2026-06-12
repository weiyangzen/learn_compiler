# Research: sources/llvm-project/libclc/clc/include/clc/math/clc_subnormal_config.h

## Purpose
This math header declares the `clc_subnormal_config` builtin family. It configures `__CLC_FUNCTION` and expands gentype templates so scalar and vector overloads are visible to OpenCL C users.

## Important APIs/Data Structures
- Callable symbols visible in the fragment include `__clc_denormals_are_zero_fp16`, `__clc_denormals_are_zero_fp32`, `__clc_denormals_are_zero_fp64`.
- Important macro definitions or required macro names include `__CLC_MATH_CLC_SUBNORMAL_CONFIG_H__`.
- The main symbol vocabulary is `__clc_denormals_are_zero_fp16`, `__clc_denormals_are_zero_fp32`, `__clc_denormals_are_zero_fp64`, `__CLC_MATH_CLC_SUBNORMAL_CONFIG_H__`, `_CLC_MATH_CLC_SUBNORMAL_CONFIG_H__`, `_CLC_DECL`, `clc_denormals_are_zero_fp16`, `clc_denormals_are_zero_fp32`, `clc_denormals_are_zero_fp64`.
- Direct include dependencies are `clc/clcfunc.h`.

## Control Flow
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.

## Dependencies
- It directly includes `clc/clcfunc.h`.
- It depends on libclc internal attributes such as `_CLC_DECL`, `_CLC_DEF`, `_CLC_OVERLOAD`, type aliases, and address-space qualifiers supplied by surrounding headers.
- Half-precision declarations are gated by `cl_khr_fp16` or related `__CLC_FPSIZE == 16` expansion.

## Integration Points
- Math integration is through public libclc math headers and matching `lib/generic/math` or target-specific implementation fragments.

## Risks
- Half-precision feature gating can accidentally expose unsupported overloads or miss required conversions.
- Math builtins are sensitive to NaN, infinity, signed-zero, subnormal, rounding, and approximate-versus-correctly-rounded behavior.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Tests should cover scalar and vector widths, extension-gated fp16/fp64 paths where present, and edge cases for NaN, infinities, signed zero, and subnormals.
