# Research: sources/llvm-project/libclc/clc/include/clc/relational/binary_decl.inc

## Purpose
This relational include contributes declarations or implementations for `binary_decl` style comparison/select builtins, preserving OpenCL scalar and vector overload behavior.

## Important APIs/Data Structures
- Important macro definitions or required macro names include `__CLC_RETTYPE`.
- The main symbol vocabulary is `__CLC_VECSIZE_OR_1`, `__CLC_RETTYPE`, `__CLC_INTN`, `__CLC_S_GENTYPE`, `__CLC_FUNCTION`, `__CLC_GENTYPE`, `_CLC_VECSIZE_OR_1`, `_CLC_RETTYPE`, `_CLC_INTN`, `_CLC_S_GENTYPE`.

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
