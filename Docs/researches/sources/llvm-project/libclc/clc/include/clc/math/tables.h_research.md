# Research: sources/llvm-project/libclc/clc/include/clc/math/tables.h

## Purpose
This math header declares the `tables` builtin family. It configures `__CLC_FUNCTION` and expands gentype templates so scalar and vector overloads are visible to OpenCL C users.

## Important APIs/Data Structures
- Important macro definitions or required macro names include `__CLC_MATH_TABLES_H__`, `__CLC_TABLE_MANGLE`, `__CLC_DECLARE_TABLE`, `__CLC_TABLE_FUNCTION`, `__CLC_TABLE_FUNCTION_VEC`, `__CLC_TABLE_FUNCTION_DECL`, `__CLC_TABLE_FUNCTION_DECL_VEC`, `__CLC_USE_TABLE`.
- The main symbol vocabulary is `__CLC_MATH_TABLES_H__`, `__CLC_TABLE_SPACE`, `__CLC_TABLE_MANGLE`, `__CLC_DECLARE_TABLE`, `__CLC_TABLE_FUNCTION`, `__CLC_TABLE_FUNCTION_VEC`, `__CLC_TABLE_FUNCTION_DECL`, `__CLC_TABLE_FUNCTION_DECL_VEC`, `__CLC_USE_TABLE`, `_CLC_MATH_TABLES_H__`.

## Control Flow
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.

## Dependencies
- It depends on libclc internal attributes such as `_CLC_DECL`, `_CLC_DEF`, `_CLC_OVERLOAD`, type aliases, and address-space qualifiers supplied by surrounding headers.
- Double-precision declarations are gated by `cl_khr_fp64` or related `__CLC_FPSIZE == 64` expansion.

## Integration Points
- Math integration is through public libclc math headers and matching `lib/generic/math` or target-specific implementation fragments.

## Risks
- Double-precision gating must match target extension support or kernels may compile with unavailable APIs.
- Math builtins are sensitive to NaN, infinity, signed-zero, subnormal, rounding, and approximate-versus-correctly-rounded behavior.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Tests should cover scalar and vector widths, extension-gated fp16/fp64 paths where present, and edge cases for NaN, infinities, signed zero, and subnormals.
