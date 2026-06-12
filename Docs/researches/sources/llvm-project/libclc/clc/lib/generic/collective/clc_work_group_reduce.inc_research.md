# Research: sources/llvm-project/libclc/clc/lib/generic/collective/clc_work_group_reduce.inc

## Purpose
This generic fragment supplies target-independent implementation code for `clc_work_group_reduce`, normally compiled via a matching `.cl` wrapper in the libclc build.

## Important APIs/Data Structures
- Callable symbols visible in the fragment include `__clc_sub_group_reduce_add`, `__clc_sub_group_reduce_min`, `__clc_sub_group_reduce_max`, `__clc_work_group_reduce_impl`, `__clc_get_num_sub_groups`, `__clc_get_sub_group_local_id`, `__clc_get_sub_group_id`, `__clc_work_group_barrier`, `__clc_work_group_reduce_add`, `__clc_work_group_reduce_min`, `__clc_work_group_reduce_max`.
- The main symbol vocabulary is `__clc_sub_group_reduce_add`, `__clc_sub_group_reduce_min`, `__clc_sub_group_reduce_max`, `__clc_work_group_reduce_impl`, `__clc_get_num_sub_groups`, `__clc_get_sub_group_local_id`, `__clc_get_sub_group_id`, `__clc_work_group_barrier`, `__clc_work_group_reduce_add`, `__clc_work_group_reduce_min`.

## Control Flow
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.

## Dependencies
- It depends on generic libclc helper builtins and OpenCL scalar/vector types selected by the including `.cl` file.

## Integration Points
- The fragment is integrated by a corresponding `.cl` wrapper and must match the declaration emitted by include headers.

## Risks
- Address-space overloads are fragile because pointer qualifiers are part of the OpenCL type contract.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
