# Research: sources/llvm-project/libclc/clc/include/clc/misc/shuffle2_decl.inc

## Purpose
This miscellaneous include supports `shuffle2_decl` vector shuffle builtins, including overload declarations or forwarding bodies for legal vector and mask shapes.

## Important APIs/Data Structures
- The main symbol vocabulary is `__CLC_VECSIZE_OR_1`, `__CLC_GENTYPE`, `__CLC_FUNCTION`, `__CLC_XCONCAT`, `__CLC_SCALAR_GENTYPE`, `__CLC_U_GENTYPE`, `_CLC_VECSIZE_OR_1`, `_CLC_OVERLOAD`, `_CLC_CONST`, `_CLC_DECL`.

## Control Flow
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.

## Dependencies
- It depends on libclc internal attributes such as `_CLC_DECL`, `_CLC_DEF`, `_CLC_OVERLOAD`, type aliases, and address-space qualifiers supplied by surrounding headers.

## Integration Points
- Shuffle integration connects OpenCL vector mask overloads to lower-level `__clc_shuffle` or `__clc_shuffle2` implementations.

## Risks
- The main risk is macro-contract drift: this fragment compiles only when the including file defines the expected symbols and type aliases consistently.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Template coverage should instantiate every legal vector size and relevant address space to catch macro expansion regressions.
