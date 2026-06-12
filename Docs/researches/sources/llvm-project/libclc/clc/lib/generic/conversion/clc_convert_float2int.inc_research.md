# Research: sources/llvm-project/libclc/clc/lib/generic/conversion/clc_convert_float2int.inc

## Purpose
This generic fragment supplies target-independent implementation code for `clc_convert_float2int`, normally compiled via a matching `.cl` wrapper in the libclc build.

## Important APIs/Data Structures
- Callable symbols visible in the fragment include `__clc_select`.
- Important macro definitions or required macro names include `__CLC_DST_MAX_S`, `__CLC_DST_MIN_S`, `__CLC_DST_MAX_U`, `__CLC_DST_MIN_U`, `__CLC_DEFINE_FUNCTION_SAT_ROUNDING_MODE`, `__CLC_DEFINE_FUNCTION_ROUNDING_MODE`.
- The main symbol vocabulary is `__clc_select`, `__clc_as_`, `__clc_rint`, `__clc_ceil`, `__clc_floor`, `__CLC_SCALAR`, `__CLC_S_GENTYPE_DST`, `__CLC_FUNCTION_S`, `__CLC_GENTYPE`, `__CLC_U_GENTYPE_DST`.

## Control Flow
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.
- Selection logic is expressed with OpenCL-style masks, preserving vector predicate semantics.

## Dependencies
- It depends on generic libclc helper builtins and OpenCL scalar/vector types selected by the including `.cl` file.

## Integration Points
- The fragment is integrated by a corresponding `.cl` wrapper and must match the declaration emitted by include headers.

## Risks
- The main risk is macro-contract drift: this fragment compiles only when the including file defines the expected symbols and type aliases consistently.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
