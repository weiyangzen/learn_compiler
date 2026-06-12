# Research: sources/llvm-project/libclc/clc/include/clc/subgroup/clc_sub_group_non_uniform_reduce.h

## Purpose
This subgroup include declares or expands `clc_sub_group_non_uniform_reduce` APIs for subgroup queries, broadcasts, reductions, scans, or non-uniform collectives.

## Important APIs/Data Structures
- Callable symbols visible in the fragment include `__clc_sub_group_non_uniform_reduce_logical_and`, `__clc_sub_group_non_uniform_reduce_logical_or`, `__clc_sub_group_non_uniform_reduce_logical_xor`.
- Important macro definitions or required macro names include `__CLC_SUBGROUP_CLC_SUB_GROUP_NON_UNIFORM_REDUCE_H__`, `__CLC_BODY`.
- The main symbol vocabulary is `__clc_sub_group_non_uniform_reduce_logical_and`, `__clc_sub_group_non_uniform_reduce_logical_or`, `__clc_sub_group_non_uniform_reduce_logical_xor`, `__CLC_SUBGROUP_CLC_SUB_GROUP_NON_UNIFORM_REDUCE_H__`, `__CLC_BODY`, `_CLC_SUBGROUP_CLC_SUB_GROUP_NON_UNIFORM_REDUCE_H__`, `_CLC_BODY`, `_CLC_DECL`, `_CLC_OVERLOAD`, `clc_sub_group_non_uniform_reduce_decl`.
- Direct include dependencies are `clc/internal/clc.h`, `clc/integer/gentype.inc`, `clc/math/gentype.inc`.

## Control Flow
- The header sets `__CLC_BODY` and delegates overload expansion to a gentype iterator include.
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.

## Dependencies
- It directly includes `clc/internal/clc.h`, `clc/integer/gentype.inc`, `clc/math/gentype.inc`.
- It depends on libclc internal attributes such as `_CLC_DECL`, `_CLC_DEF`, `_CLC_OVERLOAD`, type aliases, and address-space qualifiers supplied by surrounding headers.

## Integration Points
- Subgroup integration relies on backend lowering for lane collectives and on consistent scalar/vector overload declarations.

## Risks
- Subgroup builtins are backend-sensitive; mismatches in subgroup size or operation identity can produce target-only failures.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Backend tests should exercise supported subgroup sizes and operations on the target that lowers these builtins.
