# Research: sources/llvm-project/libclc/clc/include/clc/relational/clc_select_impl.inc

## Purpose
This relational include contributes declarations or implementations for `clc_select_impl` style comparison/select builtins, preserving OpenCL scalar and vector overload behavior.

## Important APIs/Data Structures
- The main symbol vocabulary is `__CLC_GENTYPE`, `__CLC_SELECT_FN`, `__CLC_S_GENTYPE`, `__CLC_SELECT_DEF`, `__CLC_U_GENTYPE`, `_CLC_OVERLOAD`, `_CLC_DEF`, `_CLC_GENTYPE`, `_CLC_SELECT_FN`, `_CLC_S_GENTYPE`.

## Control Flow
- Selection logic is expressed with OpenCL-style masks, preserving vector predicate semantics.

## Dependencies
- It depends on libclc internal attributes such as `_CLC_DECL`, `_CLC_DEF`, `_CLC_OVERLOAD`, type aliases, and address-space qualifiers supplied by surrounding headers.

## Integration Points
- Relational integration is through OpenCL predicate APIs that feed selection, control predicates, and vector masks in user kernels.

## Risks
- Relational builtins must preserve OpenCL mask widths and ordered/unordered NaN semantics.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Tests should compare scalar/vector mask results for ordered, unordered, finite, infinite, NaN, and signed-zero operands.
