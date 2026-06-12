# Research: sources/llvm-project/libclc/clc/include/clc/subgroup/clc_subgroup.h

## Purpose
This subgroup include declares or expands `clc_subgroup` APIs for subgroup queries, broadcasts, reductions, scans, or non-uniform collectives.

## Important APIs/Data Structures
- Callable symbols visible in the fragment include `__clc_get_sub_group_size`, `__clc_get_max_sub_group_size`, `__clc_get_num_sub_groups`, `__clc_get_enqueued_num_sub_groups`, `__clc_get_sub_group_id`, `__clc_get_sub_group_local_id`, `__clc_sub_group_all`, `__clc_sub_group_any`.
- Important macro definitions or required macro names include `__CLC_SUBGROUP_CLC_SUB_GROUP_SUBGROUP_H__`.
- The main symbol vocabulary is `__clc_get_sub_group_size`, `__clc_get_max_sub_group_size`, `__clc_get_num_sub_groups`, `__clc_get_enqueued_num_sub_groups`, `__clc_get_sub_group_id`, `__clc_get_sub_group_local_id`, `__clc_sub_group_all`, `__clc_sub_group_any`, `__CLC_SUBGROUP_CLC_SUB_GROUP_SUBGROUP_H__`, `_CLC_SUBGROUP_CLC_SUB_GROUP_SUBGROUP_H__`.
- Direct include dependencies are `clc/internal/clc.h`.

## Control Flow
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.

## Dependencies
- It directly includes `clc/internal/clc.h`.
- It depends on libclc internal attributes such as `_CLC_DECL`, `_CLC_DEF`, `_CLC_OVERLOAD`, type aliases, and address-space qualifiers supplied by surrounding headers.

## Integration Points
- Subgroup integration relies on backend lowering for lane collectives and on consistent scalar/vector overload declarations.

## Risks
- Subgroup builtins are backend-sensitive; mismatches in subgroup size or operation identity can produce target-only failures.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Backend tests should exercise supported subgroup sizes and operations on the target that lowers these builtins.
