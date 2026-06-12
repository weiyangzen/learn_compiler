# Research: sources/llvm-project/libclc/clc/include/clc/subgroup/clc_subgroup_broadcast_scalarize.inc

## Purpose
This subgroup include declares or expands `clc_subgroup_broadcast_scalarize` APIs for subgroup queries, broadcasts, reductions, scans, or non-uniform collectives.

## Important APIs/Data Structures
- Callable symbols visible in the fragment include `__clc_sub_group_broadcast`.
- The main symbol vocabulary is `__clc_sub_group_broadcast`, `__CLC_VECSIZE_OR_1`, `__CLC_GENTYPE`, `__CLC_SCALAR_GENTYPE`, `_CLC_VECSIZE_OR_1`, `_CLC_OVERLOAD`, `_CLC_DEF`, `_CLC_GENTYPE`, `_CLC_SCALAR_GENTYPE`, `clc_sub_group_broadcast`.

## Control Flow
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.
- Loop control is used for scalarizing vector operations or iterating over fixed-size lanes.

## Dependencies
- It depends on libclc internal attributes such as `_CLC_DECL`, `_CLC_DEF`, `_CLC_OVERLOAD`, type aliases, and address-space qualifiers supplied by surrounding headers.

## Integration Points
- Subgroup integration relies on backend lowering for lane collectives and on consistent scalar/vector overload declarations.

## Risks
- Scalarization templates risk lane-order bugs, missed vector sizes, and inconsistent behavior between scalar and vector overloads.
- Subgroup builtins are backend-sensitive; mismatches in subgroup size or operation identity can produce target-only failures.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Backend tests should exercise supported subgroup sizes and operations on the target that lowers these builtins.
