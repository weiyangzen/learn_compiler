# Research: sources/llvm-project/libclc/clc/include/clc/relational/clc_bitselect_decl.inc

## Purpose
This relational include contributes declarations or implementations for `clc_bitselect_decl` style comparison/select builtins, preserving OpenCL scalar and vector overload behavior.

## Important APIs/Data Structures
- Callable symbols visible in the fragment include `__clc_bitselect`.
- The main symbol vocabulary is `__clc_bitselect`, `__CLC_GENTYPE`, `_CLC_OVERLOAD`, `_CLC_CONST`, `_CLC_DECL`, `_CLC_GENTYPE`, `clc_bitselect`.

## Control Flow
- There is little runtime control flow in this file; most behavior is decided at preprocessing and overload-resolution time.

## Dependencies
- It depends on libclc internal attributes such as `_CLC_DECL`, `_CLC_DEF`, `_CLC_OVERLOAD`, type aliases, and address-space qualifiers supplied by surrounding headers.

## Integration Points
- Relational integration is through OpenCL predicate APIs that feed selection, control predicates, and vector masks in user kernels.

## Risks
- Relational builtins must preserve OpenCL mask widths and ordered/unordered NaN semantics.

## Test/Build Signals
- A useful build signal is successful OpenCL C preprocessing/compilation of the matching `.cl` wrapper that includes this header or fragment.
- Tests should compare scalar/vector mask results for ordered, unordered, finite, infinite, NaN, and signed-zero operands.
