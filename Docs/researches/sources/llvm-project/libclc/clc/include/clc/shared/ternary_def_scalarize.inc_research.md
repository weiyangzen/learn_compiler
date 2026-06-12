# Research: sources/llvm-project/libclc/clc/include/clc/shared/ternary_def_scalarize.inc

## Purpose
This shared template supports common builtin overload generation for `ternary_def_scalarize`. It avoids duplicating declaration, forwarding, scalarization, and address-space handling across libclc headers.

## Important APIs/Data Structures
- Important macro definitions or required macro names include `__CLC_MIN_VECSIZE`, `__CLC_IMPL_FUNCTION`, `__CLC_DEF_SPEC`, `__CLC_RET_TYPE`, `__CLC_ARG1_TYPE`, `__CLC_ARG2_TYPE`, `__CLC_ARG3_TYPE`, `__CLC_RET_TYPE2`, `__CLC_ARG1_TYPE2`, `__CLC_ARG2_TYPE2`, `__CLC_ARG3_TYPE2`, `__CLC_RET_TYPE3`, `__CLC_ARG1_TYPE3`, `__CLC_ARG2_TYPE3`.
- The main symbol vocabulary is `__CLC_SCALAR`, `__CLC_MIN_VECSIZE`, `__CLC_IMPL_FUNCTION`, `__CLC_FUNCTION`, `__CLC_DEF_SPEC`, `__CLC_RET_TYPE`, `__CLC_GENTYPE`, `__CLC_ARG1_TYPE`, `__CLC_ARG2_TYPE`, `__CLC_ARG3_TYPE`.
- Direct include dependencies are `clc/utils.h`.

## Control Flow
- Wrapper bodies forward directly to an implementation symbol selected by `__CLC_IMPL_FUNCTION`, so runtime behavior lives outside the declaration template.
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.

## Dependencies
- It directly includes `clc/utils.h`.
- It depends on libclc internal attributes such as `_CLC_DECL`, `_CLC_DEF`, `_CLC_OVERLOAD`, type aliases, and address-space qualifiers supplied by surrounding headers.

## Integration Points
- Shared-template integration is include-driven: caller headers set `__CLC_FUNCTION`, `__CLC_GENTYPE`, and related type macros before including this file.

## Risks
- Scalarization templates risk lane-order bugs, missed vector sizes, and inconsistent behavior between scalar and vector overloads.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Template coverage should instantiate every legal vector size and relevant address space to catch macro expansion regressions.
