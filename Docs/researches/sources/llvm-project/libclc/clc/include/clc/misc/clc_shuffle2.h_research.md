# Research: sources/llvm-project/libclc/clc/include/clc/misc/clc_shuffle2.h

## Purpose
This miscellaneous include supports `clc_shuffle2` vector shuffle builtins, including overload declarations or forwarding bodies for legal vector and mask shapes.

## Important APIs/Data Structures
- Important macro definitions or required macro names include `__CLC_MISC_CLC_SHUFFLE2_H__`, `__CLC_BODY`.
- The main symbol vocabulary is `__clc_shuffle2`, `__CLC_MISC_CLC_SHUFFLE2_H__`, `__CLC_FUNCTION`, `__CLC_BODY`, `_CLC_MISC_CLC_SHUFFLE2_H__`, `_CLC_FUNCTION`, `_CLC_BODY`, `clc_shuffle2`.
- Direct include dependencies are `clc/integer/gentype.inc`, `clc/math/gentype.inc`.

## Control Flow
- The header sets `__CLC_BODY` and delegates overload expansion to a gentype iterator include.
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.

## Dependencies
- It directly includes `clc/integer/gentype.inc`, `clc/math/gentype.inc`.
- It depends on libclc internal attributes such as `_CLC_DECL`, `_CLC_DEF`, `_CLC_OVERLOAD`, type aliases, and address-space qualifiers supplied by surrounding headers.

## Integration Points
- Shuffle integration connects OpenCL vector mask overloads to lower-level `__clc_shuffle` or `__clc_shuffle2` implementations.

## Risks
- The main risk is macro-contract drift: this fragment compiles only when the including file defines the expected symbols and type aliases consistently.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Template coverage should instantiate every legal vector size and relevant address space to catch macro expansion regressions.
