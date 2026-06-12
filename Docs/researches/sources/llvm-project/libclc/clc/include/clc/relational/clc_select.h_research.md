# Research: sources/llvm-project/libclc/clc/include/clc/relational/clc_select.h

## Purpose
This relational include contributes declarations or implementations for `clc_select` style comparison/select builtins, preserving OpenCL scalar and vector overload behavior.

## Important APIs/Data Structures
- Important macro definitions or required macro names include `__CLC_RELATIONAL_CLC_SELECT_H__`, `__CLC_SELECT_FN`, `__CLC_BODY`.
- The main symbol vocabulary is `__clc_select`, `__CLC_RELATIONAL_CLC_SELECT_H__`, `__CLC_SELECT_FN`, `__CLC_BODY`, `_CLC_RELATIONAL_CLC_SELECT_H__`, `_CLC_SELECT_FN`, `_CLC_BODY`, `clc_select`, `clc_select_decl`.
- Direct include dependencies are `clc/utils.h`, `clc/math/gentype.inc`, `clc/integer/gentype.inc`.

## Control Flow
- The header sets `__CLC_BODY` and delegates overload expansion to a gentype iterator include.
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.
- Selection logic is expressed with OpenCL-style masks, preserving vector predicate semantics.

## Dependencies
- It directly includes `clc/utils.h`, `clc/math/gentype.inc`, `clc/integer/gentype.inc`.
- It depends on libclc internal attributes such as `_CLC_DECL`, `_CLC_DEF`, `_CLC_OVERLOAD`, type aliases, and address-space qualifiers supplied by surrounding headers.

## Integration Points
- Relational integration is through OpenCL predicate APIs that feed selection, control predicates, and vector masks in user kernels.

## Risks
- Relational builtins must preserve OpenCL mask widths and ordered/unordered NaN semantics.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Tests should compare scalar/vector mask results for ordered, unordered, finite, infinite, NaN, and signed-zero operands.
