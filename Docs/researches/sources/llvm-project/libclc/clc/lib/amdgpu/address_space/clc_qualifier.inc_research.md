# Research: sources/llvm-project/libclc/clc/lib/amdgpu/address_space/clc_qualifier.inc

## Purpose
This AMDGPU fragment supplies target-specific code for `clc_qualifier`, usually wrapping AMDGPU builtins or specializing generic math/subgroup behavior for that backend.

## Important APIs/Data Structures
- Callable symbols visible in the fragment include `__clc_get_fence`, `__clc_to_global`, `__clc_to_local`, `__clc_to_private`.
- The main symbol vocabulary is `__clc_get_fence`, `__clc_to_global`, `__clc_to_local`, `__clc_to_private`, `__CLC_CONST_TYPE`, `_CLC_OVERLOAD`, `_CLC_DEF`, `_CLC_CONST`, `_CLC_CONST_TYPE`, `clc_get_fence`.

## Control Flow
- There is little runtime control flow in this file; most behavior is decided at preprocessing and overload-resolution time.

## Dependencies
- It depends on AMDGPU target support, backend builtin availability, and the generic libclc ABI for matching public declarations.

## Integration Points
- The fragment plugs into the AMDGPU source list and must preserve the same ABI as generic declarations while using target-specific operations.

## Risks
- Address-space overloads are fragile because pointer qualifiers are part of the OpenCL type contract.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- AMDGPU-specific build and codegen tests are important because these fragments may depend on backend intrinsics or attributes.
