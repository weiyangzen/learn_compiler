# Research: sources/llvm-project/compiler-rt/lib/builtins/hexagon/common_entry_exit_abi2.S

## Purpose
Provides Hexagon ABI2 common save/restore thunks for Hexagon compiler-rt.

## Important APIs/Data Structures
Important symbols/data contracts: `__save_r16_through_r27` down to `__save_r16_through_r17`, restore/deallocframe variants, and `__deallocframe`. Data is carried in Hexagon general registers and register pairs; floating files use explicit sign/exponent/mantissa fields and predicate registers.

## Control Flow
Control flow is hand-written assembly: families of fall-through save/restore sequences cover callee-saved register ranges r16-r27. Error, denormal, saturation, or fallback labels are local to the routine family.

## Dependencies
Uses standalone Hexagon assembly syntax and local `FUNCTION_BEGIN`/`FUNCTION_END` macros where present.

## Integration Points
Integrated into Hexagon compiler-rt as target-specific runtime helpers. LLVM/Clang-generated libcalls and Hexagon backend patterns can reference the exported `__hexagon_*`, `__qdsp_*`, or fast aliases depending on ABI/library selection.

## Risks
Risks are compiler/backend agreement on which registers are saved, LR clobber semantics, frame offsets, and tail-call return ordering.

## Test/Build Signals
Build signal is successful assembly for the intended Hexagon architecture variants. Tests should compare against C/IEEE reference behavior for normal and boundary values, verify alias symbols link, and exercise architecture-specific packet branches where present.
