# Research: sources/llvm-project/compiler-rt/lib/builtins/hexagon/dfaddsub.S

## Purpose
Provides double-precision addition/subtraction for Hexagon compiler-rt.

## Important APIs/Data Structures
Important symbols/data contracts: `__hexagon_adddf3`, `__hexagon_subdf3` plus `__qdsp_`, `__hexagon_fast_`, and `__hexagon_fast2_` aliases. Data is carried in Hexagon general registers and register pairs; floating files use explicit sign/exponent/mantissa fields and predicate registers.

## Control Flow
Control flow is hand-written assembly: classifies operands, aligns significands, adds/subtracts by sign, normalizes, rounds, and handles exceptional double values. Error, denormal, saturation, or fallback labels are local to the routine family.

## Dependencies
Uses standalone Hexagon assembly syntax, register-pair conventions, and local alias macros for qdsp/fast symbol names.

## Integration Points
Integrated into Hexagon compiler-rt as target-specific runtime helpers. LLVM/Clang-generated libcalls and Hexagon backend patterns can reference the exported `__hexagon_*`, `__qdsp_*`, or fast aliases depending on ABI/library selection.

## Risks
Risks are ABI register preservation, packet scheduling/architecture-version differences, exact IEEE edge cases, alias symbol compatibility, and lack of C-level type checking in assembly.

## Test/Build Signals
Build signal is successful assembly for the intended Hexagon architecture variants. Tests should compare against C/IEEE reference behavior for normal and boundary values, verify alias symbols link, and exercise architecture-specific packet branches where present.
