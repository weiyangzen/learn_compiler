# Research: sources/llvm-project/libclc/clc/include/clc/math/gentype.inc

## Purpose
This math include fragment is a reusable declaration or helper template for the libclc math layer. It is included by typed wrappers after the caller defines the expected `__CLC_*` macro contract.

## Important APIs/Data Structures
- Callable symbols visible in the fragment include `__clc_denormals_are_zero_fp32`, `__clc_denormals_are_zero_fp64`, `__clc_denormals_are_zero_fp16`.
- Important macro definitions or required macro names include `__CLC_GENTYPE`, `__CLC_AS_GENTYPE`, `__CLC_CONVERT_GENTYPE`, `__CLC_HALFN`, `__CLC_FLOATN`, `__CLC_DOUBLEN`, `__CLC_CHARN`, `__CLC_SHORTN`, `__CLC_INTN`, `__CLC_LONGN`, `__CLC_UCHARN`, `__CLC_USHORTN`, `__CLC_UINTN`, `__CLC_ULONGN`.
- The main symbol vocabulary is `__clc_as_`, `__clc_convert_`, `__clc_convert_half`, `__clc_convert_float`, `__clc_convert_double`, `__clc_denormals_are_zero_fp32`, `__clc_denormals_are_zero_fp64`, `__clc_denormals_are_zero_fp16`, `__CLC_GENTYPE`, `__CLC_XCONCAT`.
- Direct include dependencies are `clc/clcfunc.h`, `clc/utils.h`.

## Control Flow
- The header sets `__CLC_BODY` and delegates overload expansion to a gentype iterator include.
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.

## Dependencies
- It directly includes `clc/clcfunc.h`, `clc/utils.h`.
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
