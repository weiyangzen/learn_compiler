# Research: sources/llvm-project/libclc/clc/include/clc/relational/relational.h

## Purpose
This relational include contributes declarations or implementations for `relational` style comparison/select builtins, preserving OpenCL scalar and vector overload behavior.

## Important APIs/Data Structures
- Important macro definitions or required macro names include `__CLC_RELATIONAL_RELATIONAL_H__`, `_CLC_DEFINE_SIMPLE_RELATIONAL_BINARY`, `_CLC_DEFINE_ISFPCLASS_VEC`, `_CLC_DEFINE_ISFPCLASS`.
- The main symbol vocabulary is `__CLC_RELATIONAL_RELATIONAL_H__`, `__CLC_FUNCTION`, `_CLC_RELATIONAL_RELATIONAL_H__`, `_CLC_DEFINE_SIMPLE_RELATIONAL_BINARY`, `_CLC_FUNCTION`, `_CLC_DEF`, `_CLC_OVERLOAD`, `_CLC_RELATIONAL_OP`, `_CLC_DEFINE_ISFPCLASS_VEC`, `_CLC_DEFINE_ISFPCLASS`.

## Control Flow
- Preprocessor branches gate feature extensions, floating-point widths, vector sizes, generic address space support, or include guards.

## Dependencies
- It depends on libclc internal attributes such as `_CLC_DECL`, `_CLC_DEF`, `_CLC_OVERLOAD`, type aliases, and address-space qualifiers supplied by surrounding headers.

## Integration Points
- Relational integration is through OpenCL predicate APIs that feed selection, control predicates, and vector masks in user kernels.

## Risks
- Relational builtins must preserve OpenCL mask widths and ordered/unordered NaN semantics.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Tests should compare scalar/vector mask results for ordered, unordered, finite, infinite, NaN, and signed-zero operands.
