# Research: sources/llvm-project/libclc/clc/lib/generic/geometric/clc_fast_distance.inc

## Purpose
This generic fragment supplies target-independent implementation code for `clc_fast_distance`, normally compiled via a matching `.cl` wrapper in the libclc build.

## Important APIs/Data Structures
- Callable symbols visible in the fragment include `__clc_fast_distance`, `__clc_fast_length`.
- The main symbol vocabulary is `__clc_fast_distance`, `__clc_fast_length`, `__CLC_VECSIZE_OR_1`, `__CLC_SCALAR_GENTYPE`, `__CLC_GENTYPE`, `_CLC_VECSIZE_OR_1`, `_CLC_OVERLOAD`, `_CLC_DEF`, `_CLC_SCALAR_GENTYPE`, `_CLC_GENTYPE`.

## Control Flow
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.

## Dependencies
- It depends on generic libclc helper builtins and OpenCL scalar/vector types selected by the including `.cl` file.

## Integration Points
- The fragment is integrated by a corresponding `.cl` wrapper and must match the declaration emitted by include headers.

## Risks
- The main risk is macro-contract drift: this fragment compiles only when the including file defines the expected symbols and type aliases consistently.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
