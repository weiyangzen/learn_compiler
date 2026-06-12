# Research: sources/linux/tools/include/linux/compiler_types.h

## Purpose
Defines compiler feature probes and scalar type normalization used by the tools compiler layer.

## Important APIs/data structures
Fallback `__has_builtin`, `asm_goto_output`, and `__unqual_scalar_typeof` with scalar `_Generic` cases.

## Control flow
Includes context-analysis stubs, then compiler-specific definitions for GCC-family compilers. The scalar helper maps qualified signed/unsigned scalar types to unqualified expressions while leaving non-scalars unchanged.

## Dependencies
Includes `linux/compiler-context-analysis.h` and `linux/compiler-gcc.h` when `__GNUC__` is set.

## Integration points
Loaded by `linux/compiler.h` before most compiler-facing macros are defined.

## Risks
Uses C11 `_Generic` and GNU `typeof`, so non-GNU/non-C11 compilers may fail.

## Test/build signals
Build with GCC/Clang in the repository's supported language mode; type-generic macro users provide practical coverage.
