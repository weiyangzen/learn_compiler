# Research: sources/llvm-project/libclc/clc/include/clc/subgroup/clc_sub_group_scan.inc

## Purpose
This subgroup include declares or expands `clc_sub_group_scan` APIs for subgroup queries, broadcasts, reductions, scans, or non-uniform collectives.

## Important APIs/Data Structures
- Callable symbols visible in the fragment include `__clc_sub_group_scan_inclusive_add`, `__clc_sub_group_scan_inclusive_min`, `__clc_sub_group_scan_inclusive_max`, `__clc_sub_group_scan_exclusive_add`, `__clc_sub_group_scan_exclusive_min`, `__clc_sub_group_scan_exclusive_max`.
- The main symbol vocabulary is `__clc_sub_group_scan_inclusive_add`, `__clc_sub_group_scan_inclusive_min`, `__clc_sub_group_scan_inclusive_max`, `__clc_sub_group_scan_exclusive_add`, `__clc_sub_group_scan_exclusive_min`, `__clc_sub_group_scan_exclusive_max`, `__CLC_SCALAR`, `__CLC_GENTYPE`, `_CLC_SCALAR`, `_CLC_DECL`.

## Control Flow
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.

## Dependencies
- It depends on libclc internal attributes such as `_CLC_DECL`, `_CLC_DEF`, `_CLC_OVERLOAD`, type aliases, and address-space qualifiers supplied by surrounding headers.

## Integration Points
- Subgroup integration relies on backend lowering for lane collectives and on consistent scalar/vector overload declarations.

## Risks
- Subgroup builtins are backend-sensitive; mismatches in subgroup size or operation identity can produce target-only failures.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Backend tests should exercise supported subgroup sizes and operations on the target that lowers these builtins.
