# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/ConvertComplexPow.cpp

## Purpose
`ConvertComplexPow.cpp` replaces MLIR complex power operations with calls to the C/Fortran runtime math functions that implement complex exponentiation. It handles both complex raised to integer (`complex.powi`) and complex raised to complex (`complex.pow`).

## Important APIs/Data Structures
- `ConvertComplexPowPass` is the generated module pass.
- `getOrDeclare` returns an existing `func.func` declaration or creates one with FIR runtime attributes.
- Function selection is based on complex element bit width and integer exponent bit width.
- Fast-math attributes from the original complex op are copied to the generated `fir.call`.

## Control Flow
The pass walks all operations in the module. For `complex::PowiOp`, it computes the complex element width and exponent integer width, selects one of `cpowi`, `cpowk`, `zpowi`, `zpowk`, `cqpowi`, or `cqpowk`, creates a call with `{base, intExp}`, replaces all uses, and erases the op. For `complex::PowOp`, it selects `cpowf`, `cpow`, or `CPowF128` based on real width, emits the call, replaces uses, and erases the op. Unsupported widths are skipped.

## Dependencies
The file depends on MLIR complex, arithmetic, func, and FIR dialects; `fir::FirOpBuilder`; runtime entry-name macros from `flang/Runtime/entry-names.h`; and `fir::FIROpsDialect` runtime attribute conventions.

## Integration Points
This pass is a module-level legalization step before complex dialect operations are lowered away. It creates runtime function declarations directly in the module and emits `fir.call`, leaving call lowering to subsequent FIR/LLVM conversion.

## Risks
Unsupported real or exponent widths remain unchanged, so pipeline legality must either permit them or reject them later. The code assumes complex element types are MLIR float types and integer exponents are integer types. Runtime naming is split between C library names and Flang `RTNAME_STRING` macros, so ABI naming changes require updates here.

## Test/Build Signals
Tests should cover all supported width combinations, generated declaration attributes, fast-math propagation, and unsupported-width no-op behavior. A useful build signal is successful dependent dialect registration for FIR, complex, arith, and func dialects.
