# Research: sources/llvm-project/libclc/clc/include/clc/math/clc_sincos_helpers_fp64_decl.inc

## Purpose
This math include fragment is a reusable declaration or helper template for the libclc math layer. It is included by typed wrappers after the caller defines the expected `__CLC_*` macro contract.

## Important APIs/Data Structures
- Callable symbols visible in the fragment include `__clc_sincos_reduced_eval`, `__clc_sincospi_reduced_eval`, `__clc_tan_reduced_eval`, `__clc_remainder_piby2_small`, `__clc_remainder_piby2_large`, `__clc_argReductionS`.
- Important macro definitions or required macro names include `__CLC_SINCOS_RET_GENTYPE`.
- The main symbol vocabulary is `__clc_sincos_ret_`, `__clc_sincos_reduced_eval`, `__clc_sincospi_reduced_eval`, `__clc_tan_reduced_eval`, `__clc_remainder_piby2_small`, `__clc_remainder_piby2_large`, `__clc_argReductionS`, `__CLC_XCONCAT`, `__CLC_GENTYPE`, `__CLC_SINCOS_RET_GENTYPE`.

## Control Flow
- There is little runtime control flow in this file; most behavior is decided at preprocessing and overload-resolution time.

## Dependencies
- It depends on libclc internal attributes such as `_CLC_DECL`, `_CLC_DEF`, `_CLC_OVERLOAD`, type aliases, and address-space qualifiers supplied by surrounding headers.

## Integration Points
- Math integration is through public libclc math headers and matching `lib/generic/math` or target-specific implementation fragments.

## Risks
- Math builtins are sensitive to NaN, infinity, signed-zero, subnormal, rounding, and approximate-versus-correctly-rounded behavior.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Tests should cover scalar and vector widths, extension-gated fp16/fp64 paths where present, and edge cases for NaN, infinities, signed zero, and subnormals.
