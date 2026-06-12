# Research: sources/llvm-project/libclc/clc/lib/amdgpu/subgroup/clc_amdgpu_permlanex16.inc

## Purpose
This AMDGPU fragment supplies target-specific code for `clc_amdgpu_permlanex16`, usually wrapping AMDGPU builtins or specializing generic math/subgroup behavior for that backend.

## Important APIs/Data Structures
- Callable symbols visible in the fragment include `__clc_amdgpu_permlanex16`.
- The main symbol vocabulary is `__clc_amdgpu_permlanex16`, `__CLC_SCALAR`, `__CLC_GENSIZE`, `__CLC_FPSIZE`, `__CLC_GENTYPE`, `__CLC_AS_U_GENTYPE`, `__CLC_AS_GENTYPE`, `__CLC_U_GENTYPE`, `_CLC_SCALAR`, `_CLC_GENSIZE`.

## Control Flow
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.

## Dependencies
- It depends on AMDGPU target support, backend builtin availability, and the generic libclc ABI for matching public declarations.

## Integration Points
- The fragment plugs into the AMDGPU source list and must preserve the same ABI as generic declarations while using target-specific operations.

## Risks
- Double-precision gating must match target extension support or kernels may compile with unavailable APIs.
- Subgroup builtins are backend-sensitive; mismatches in subgroup size or operation identity can produce target-only failures.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Backend tests should exercise supported subgroup sizes and operations on the target that lowers these builtins.
- AMDGPU-specific build and codegen tests are important because these fragments may depend on backend intrinsics or attributes.
