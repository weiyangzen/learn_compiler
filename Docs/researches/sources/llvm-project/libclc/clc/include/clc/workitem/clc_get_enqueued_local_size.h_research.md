# Research: sources/llvm-project/libclc/clc/include/clc/workitem/clc_get_enqueued_local_size.h

## Purpose
This work-item header declares the `clc_get_enqueued_local_size` execution-geometry query builtin and exposes the runtime-provided value through the `__clc_*` naming layer.

## Important APIs/Data Structures
- Callable symbols visible in the fragment include `__clc_get_enqueued_local_size`.
- Important macro definitions or required macro names include `__CLC_WORKITEM_CLC_GET_ENQUEUED_LOCAL_SIZE_H__`.
- The main symbol vocabulary is `__clc_get_enqueued_local_size`, `__CLC_WORKITEM_CLC_GET_ENQUEUED_LOCAL_SIZE_H__`, `_CLC_WORKITEM_CLC_GET_ENQUEUED_LOCAL_SIZE_H__`, `_CLC_OVERLOAD`, `_CLC_CONST`, `_CLC_DECL`, `clc_get_enqueued_local_size`.
- Direct include dependencies are `clc/internal/clc.h`.

## Control Flow
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.

## Dependencies
- It directly includes `clc/internal/clc.h`.
- It depends on libclc internal attributes such as `_CLC_DECL`, `_CLC_DEF`, `_CLC_OVERLOAD`, type aliases, and address-space qualifiers supplied by surrounding headers.

## Integration Points
- Work-item integration bridges user-visible query builtins to runtime/compiler-provided intrinsic implementations for ND-range metadata.

## Risks
- Work-item query declarations must match compiler/runtime intrinsics exactly, because wrong return types silently corrupt indexing logic.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Runtime tests should validate returned IDs/sizes across one-, two-, and three-dimensional ND-ranges.
