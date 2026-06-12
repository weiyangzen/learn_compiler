# Research: sources/llvm-project/libclc/clc/include/clc/subgroup/clc_subgroup_broadcast.inc

## Purpose
This subgroup include declares or expands `clc_subgroup_broadcast` APIs for subgroup queries, broadcasts, reductions, scans, or non-uniform collectives.

## Important APIs/Data Structures
- The main symbol vocabulary is `__CLC_GENTYPE`, `__CLC_FUNCTION`, `_CLC_OVERLOAD`, `_CLC_DECL`, `_CLC_CONST`, `_CLC_GENTYPE`, `_CLC_FUNCTION`.

## Control Flow
- There is little runtime control flow in this file; most behavior is decided at preprocessing and overload-resolution time.

## Dependencies
- It depends on libclc internal attributes such as `_CLC_DECL`, `_CLC_DEF`, `_CLC_OVERLOAD`, type aliases, and address-space qualifiers supplied by surrounding headers.

## Integration Points
- Subgroup integration relies on backend lowering for lane collectives and on consistent scalar/vector overload declarations.

## Risks
- Subgroup builtins are backend-sensitive; mismatches in subgroup size or operation identity can produce target-only failures.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Backend tests should exercise supported subgroup sizes and operations on the target that lowers these builtins.
