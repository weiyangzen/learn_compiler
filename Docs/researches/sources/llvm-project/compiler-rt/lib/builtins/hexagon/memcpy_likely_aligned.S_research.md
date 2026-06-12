# Research: sources/llvm-project/compiler-rt/lib/builtins/hexagon/memcpy_likely_aligned.S

## Purpose
Provides likely-aligned memcpy helper for min 32 bytes and multiple of 8 bytes for Hexagon compiler-rt.

## Important APIs/Data Structures
Important symbols/data contracts: `__hexagon_memcpy_likely_aligned_min32bytes_mult8bytes` and qdsp alias. Data is carried in Hexagon general registers and register pairs; floating files use explicit sign/exponent/mantissa fields and predicate registers.

## Control Flow
Control flow is hand-written assembly: checks alignment assumptions, performs paired loads/stores loop, and falls back to `memcpy`/`memcpy@PLT` when needed. Error, denormal, saturation, or fallback labels are local to the routine family.

## Dependencies
Uses standalone Hexagon assembly syntax and local `FUNCTION_BEGIN`/`FUNCTION_END` macros where present.

## Integration Points
Integrated into Hexagon compiler-rt as target-specific runtime helpers. LLVM/Clang-generated libcalls and Hexagon backend patterns can reference the exported `__hexagon_*`, `__qdsp_*`, or fast aliases depending on ABI/library selection.

## Risks
Risks are unchecked alignment/size preconditions, overlap assumptions for forward copy, volatile semantics, fallback symbol resolution, and register preservation.

## Test/Build Signals
Build signal is successful assembly for the intended Hexagon architecture variants. Tests should compare against C/IEEE reference behavior for normal and boundary values, verify alias symbols link, and exercise architecture-specific packet branches where present.
