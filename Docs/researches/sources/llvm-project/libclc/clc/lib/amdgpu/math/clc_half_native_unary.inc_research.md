# Research: sources/llvm-project/libclc/clc/lib/amdgpu/math/clc_half_native_unary.inc

## Purpose
This AMDGPU fragment supplies target-specific code for `clc_half_native_unary`, usually wrapping AMDGPU builtins or specializing generic math/subgroup behavior for that backend.

## Important APIs/Data Structures
- Important macro definitions or required macro names include `__CLC_HALF_FUNC`, `__CLC_NATIVE_FUNC`.
- The main symbol vocabulary is `__clc_half_`, `__clc_native_`, `__CLC_HALF_FUNC`, `__CLC_CONCAT`, `__CLC_NATIVE_FUNC`, `__CLC_GENTYPE`, `__CLC_FUNC`, `_CLC_HALF_FUNC`, `_CLC_CONCAT`, `_CLC_NATIVE_FUNC`.
- Direct include dependencies are `clc/utils.h`.

## Control Flow
- There is little runtime control flow in this file; most behavior is decided at preprocessing and overload-resolution time.

## Dependencies
- It directly includes `clc/utils.h`.
- It depends on AMDGPU target support, backend builtin availability, and the generic libclc ABI for matching public declarations.

## Integration Points
- The fragment plugs into the AMDGPU source list and must preserve the same ABI as generic declarations while using target-specific operations.

## Risks
- Math builtins are sensitive to NaN, infinity, signed-zero, subnormal, rounding, and approximate-versus-correctly-rounded behavior.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Tests should cover scalar and vector widths, extension-gated fp16/fp64 paths where present, and edge cases for NaN, infinities, signed zero, and subnormals.
- AMDGPU-specific build and codegen tests are important because these fragments may depend on backend intrinsics or attributes.
