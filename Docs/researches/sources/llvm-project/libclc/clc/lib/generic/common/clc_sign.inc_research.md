# Research: sources/llvm-project/libclc/clc/lib/generic/common/clc_sign.inc

## Purpose
This generic fragment supplies target-independent implementation code for `clc_sign`, normally compiled via a matching `.cl` wrapper in the libclc build.

## Important APIs/Data Structures
- Callable symbols visible in the fragment include `__clc_sign`, `__clc_isnan`, `__clc_select`, `__clc_copysign`.
- The main symbol vocabulary is `__clc_sign`, `__clc_isnan`, `__clc_select`, `__clc_copysign`, `__CLC_GENTYPE`, `__CLC_S_GENTYPE`, `__CLC_FP_LIT`, `_CLC_DEF`, `_CLC_OVERLOAD`, `_CLC_GENTYPE`.

## Control Flow
- Selection logic is expressed with OpenCL-style masks, preserving vector predicate semantics.

## Dependencies
- It depends on generic libclc helper builtins and OpenCL scalar/vector types selected by the including `.cl` file.

## Integration Points
- The fragment is integrated by a corresponding `.cl` wrapper and must match the declaration emitted by include headers.

## Risks
- The main risk is macro-contract drift: this fragment compiles only when the including file defines the expected symbols and type aliases consistently.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
