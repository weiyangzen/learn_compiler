# Research: sources/llvm-project/libclc/clc/include/clc/relational/clc_all.h

## Purpose
This relational include contributes declarations or implementations for `clc_all` style comparison/select builtins, preserving OpenCL scalar and vector overload behavior.

## Important APIs/Data Structures
- Callable symbols visible in the fragment include `__clc_all`.
- Important macro definitions or required macro names include `__CLC_RELATIONAL_CLC_ALL_H__`, `_CLC_ALL_DECL`, `_CLC_VECTOR_ALL_DECL`.
- The main symbol vocabulary is `__clc_all`, `__CLC_RELATIONAL_CLC_ALL_H__`, `_CLC_RELATIONAL_CLC_ALL_H__`, `_CLC_ALL_DECL`, `_CLC_OVERLOAD`, `_CLC_CONST`, `_CLC_DECL`, `_CLC_VECTOR_ALL_DECL`, `clc_all`.
- Direct include dependencies are `clc/clcfunc.h`.

## Control Flow
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.

## Dependencies
- It directly includes `clc/clcfunc.h`.
- It depends on libclc internal attributes such as `_CLC_DECL`, `_CLC_DEF`, `_CLC_OVERLOAD`, type aliases, and address-space qualifiers supplied by surrounding headers.

## Integration Points
- Relational integration is through OpenCL predicate APIs that feed selection, control predicates, and vector masks in user kernels.

## Risks
- Relational builtins must preserve OpenCL mask widths and ordered/unordered NaN semantics.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Tests should compare scalar/vector mask results for ordered, unordered, finite, infinite, NaN, and signed-zero operands.
