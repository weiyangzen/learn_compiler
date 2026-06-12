# Research: sources/llvm-project/libclc/clc/lib/amdgpu/math/clc_native_log10.inc

## Purpose
This AMDGPU fragment supplies target-specific code for `clc_native_log10`, usually wrapping AMDGPU builtins or specializing generic math/subgroup behavior for that backend.

## Important APIs/Data Structures
- Callable symbols visible in the fragment include `__clc_native_log10`, `__clc_native_log2`.
- The main symbol vocabulary is `__clc_native_log10`, `__clc_native_log2`, `__CLC_GENTYPE`, `_CLC_OVERLOAD`, `_CLC_DEF`, `_CLC_GENTYPE`, `clc_native_log10`, `clc_native_log2`.

## Control Flow
- There is little runtime control flow in this file; most behavior is decided at preprocessing and overload-resolution time.

## Dependencies
- It depends on AMDGPU target support, backend builtin availability, and the generic libclc ABI for matching public declarations.

## Integration Points
- The fragment plugs into the AMDGPU source list and must preserve the same ABI as generic declarations while using target-specific operations.

## Risks
- Math builtins are sensitive to NaN, infinity, signed-zero, subnormal, rounding, and approximate-versus-correctly-rounded behavior.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Tests should cover scalar and vector widths, extension-gated fp16/fp64 paths where present, and edge cases for NaN, infinities, signed zero, and subnormals.
- AMDGPU-specific build and codegen tests are important because these fragments may depend on backend intrinsics or attributes.
