# Research: sources/llvm-project/libclc/clc/lib/amdgpu/math/clc_amdgpu_log.inc

## Purpose
This AMDGPU fragment supplies target-specific code for `clc_amdgpu_log`, usually wrapping AMDGPU builtins or specializing generic math/subgroup behavior for that backend.

## Important APIs/Data Structures
- The main symbol vocabulary is `__CLC_SCALAR`, `_CLC_SCALAR`, `clc_log_base`.
- Direct include dependencies are `clc_log_base.inc`.

## Control Flow
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.

## Dependencies
- It directly includes `clc_log_base.inc`.
- It depends on AMDGPU target support, backend builtin availability, and the generic libclc ABI for matching public declarations.

## Integration Points
- The fragment plugs into the AMDGPU source list and must preserve the same ABI as generic declarations while using target-specific operations.

## Risks
- Math builtins are sensitive to NaN, infinity, signed-zero, subnormal, rounding, and approximate-versus-correctly-rounded behavior.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Tests should cover scalar and vector widths, extension-gated fp16/fp64 paths where present, and edge cases for NaN, infinities, signed zero, and subnormals.
- AMDGPU-specific build and codegen tests are important because these fragments may depend on backend intrinsics or attributes.
