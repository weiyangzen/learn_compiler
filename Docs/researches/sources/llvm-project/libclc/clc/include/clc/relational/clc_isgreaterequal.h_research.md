# Research: sources/llvm-project/libclc/clc/include/clc/relational/clc_isgreaterequal.h

## Purpose
This relational include contributes declarations or implementations for `clc_isgreaterequal` style comparison/select builtins, preserving OpenCL scalar and vector overload behavior.

## Important APIs/Data Structures
- Important macro definitions or required macro names include `__CLC_RELATIONAL_CLC_ISGREATEREQUAL_H__`, `__CLC_BODY`.
- The main symbol vocabulary is `__clc_isgreaterequal`, `__CLC_RELATIONAL_CLC_ISGREATEREQUAL_H__`, `__CLC_FUNCTION`, `__CLC_BODY`, `_CLC_RELATIONAL_CLC_ISGREATEREQUAL_H__`, `_CLC_FUNCTION`, `_CLC_BODY`, `clc_isgreaterequal`.
- Direct include dependencies are `clc/math/gentype.inc`.

## Control Flow
- The header sets `__CLC_BODY` and delegates overload expansion to a gentype iterator include.
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.

## Dependencies
- It directly includes `clc/math/gentype.inc`.
- It depends on libclc internal attributes such as `_CLC_DECL`, `_CLC_DEF`, `_CLC_OVERLOAD`, type aliases, and address-space qualifiers supplied by surrounding headers.

## Integration Points
- Relational integration is through OpenCL predicate APIs that feed selection, control predicates, and vector masks in user kernels.

## Risks
- Relational builtins must preserve OpenCL mask widths and ordered/unordered NaN semantics.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Tests should compare scalar/vector mask results for ordered, unordered, finite, infinite, NaN, and signed-zero operands.
