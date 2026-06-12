# Research: sources/llvm-project/compiler-rt/lib/builtins/hexagon/memcpy_forward_vp4cp4n2.S

## Purpose
Provides compiler-only forward volatile word-copy helper for Hexagon compiler-rt.

## Important APIs/Data Structures
Important symbols/data contracts: `hexagon_memcpy_forward_vp4cp4n2`. Data is carried in Hexagon general registers and register pairs; floating files use explicit sign/exponent/mantissa fields and predicate registers.

## Control Flow
Control flow is hand-written assembly: copies aligned 32-bit words forward with prologue/main/epilogue loops optimized for Hexagon packets. Error, denormal, saturation, or fallback labels are local to the routine family.

## Dependencies
Uses standalone Hexagon assembly syntax, register-pair conventions, and local alias macros for qdsp/fast symbol names.

## Integration Points
Integrated into Hexagon compiler-rt as target-specific runtime helpers. LLVM/Clang-generated libcalls and Hexagon backend patterns can reference the exported `__hexagon_*`, `__qdsp_*`, or fast aliases depending on ABI/library selection.

## Risks
Risks are unchecked alignment/size preconditions, overlap assumptions for forward copy, volatile semantics, fallback symbol resolution, and register preservation.

## Test/Build Signals
Build signal is successful assembly for the intended Hexagon architecture variants. Tests should compare against C/IEEE reference behavior for normal and boundary values, verify alias symbols link, and exercise architecture-specific packet branches where present.
