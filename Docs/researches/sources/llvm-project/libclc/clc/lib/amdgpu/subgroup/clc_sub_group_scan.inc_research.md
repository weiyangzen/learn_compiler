# Research: sources/llvm-project/libclc/clc/lib/amdgpu/subgroup/clc_sub_group_scan.inc

## Purpose
This AMDGPU fragment supplies target-specific code for `clc_sub_group_scan`, usually wrapping AMDGPU builtins or specializing generic math/subgroup behavior for that backend.

## Important APIs/Data Structures
- Callable symbols visible in the fragment include `__clc_amdgpu_permlanex16`, `__clc_sub_group_broadcast`, `__clc_get_sub_group_local_id`, `__clc_amdgpu_ds_swizzle_bcastx2_lane0`, `__clc_amdgpu_ds_swizzle_bcastx4_lane1`, `__clc_amdgpu_ds_swizzle_bcastx8_lane3`, `__clc_amdgpu_ds_swizzle_bcastx16_lane7`, `__clc_amdgpu_ds_swizzle_bcastx32_lane15`, `__clc_amdgpu_ds_swizzle_quad_perm_shift_right1`.
- Important macro definitions or required macro names include `__CLC_GEN_MAX`, `__CLC_GEN_MIN`.
- The main symbol vocabulary is `__clc_amdgpu_permlanex16`, `__clc_sub_group_broadcast`, `__clc_get_sub_group_local_id`, `__clc_amdgpu_ds_swizzle_bcastx2_lane0`, `__clc_amdgpu_ds_swizzle_bcastx4_lane1`, `__clc_amdgpu_ds_swizzle_bcastx8_lane3`, `__clc_amdgpu_ds_swizzle_bcastx16_lane7`, `__clc_amdgpu_ds_swizzle_bcastx32_lane15`, `__clc_amdgpu_ds_swizzle_quad_perm_shift_right1`, `__CLC_SCALAR`.

## Control Flow
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.
- Conditional expressions encode lane-wise selection or numeric edge-case handling without divergent statement-level branches.

## Dependencies
- It depends on AMDGPU target support, backend builtin availability, and the generic libclc ABI for matching public declarations.

## Integration Points
- The fragment plugs into the AMDGPU source list and must preserve the same ABI as generic declarations while using target-specific operations.

## Risks
- Subgroup builtins are backend-sensitive; mismatches in subgroup size or operation identity can produce target-only failures.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Backend tests should exercise supported subgroup sizes and operations on the target that lowers these builtins.
- AMDGPU-specific build and codegen tests are important because these fragments may depend on backend intrinsics or attributes.
