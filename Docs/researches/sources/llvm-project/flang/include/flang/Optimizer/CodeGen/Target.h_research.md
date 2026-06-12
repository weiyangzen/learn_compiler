# Research: sources/llvm-project/flang/include/flang/Optimizer/CodeGen/Target.h

## Purpose

`Target.h` declares target- and ABI-specific lowering rules used when presenting FIR values as LLVM dialect function signatures and memory layouts.

## Important APIs and Data Structures

`fir::details::Attributes` records ABI attributes such as alignment, `byval`, `sret`, append behavior, and integer zero/sign extension. `CodeGenSpecifics` defines `TypeAndAttr`, `Marshalling`, factory methods `get`, and virtual methods for complex, boxchar, struct, and integer argument/return lowering. It also exposes target CPU, tune CPU, target features, data layout, kind mapping, and C `int` width.

## Control Flow

The static factory selects a target-specific `CodeGenSpecifics` implementation from MLIR context, LLVM triple, kind mapping, target CPU/features, data layout, and optional tune CPU. CodeGen then queries virtual methods to transform FIR-level signatures into ABI-compliant LLVM representations.

## Dependencies

Dependencies include FIR types, kind mapping, MLIR LLVM attributes, MLIR data layout, LLVM triple parsing, and standard memory/vector/tuple types.

## Integration Points

`LLVMTypeConverter` owns target specifics and uses them while converting FIR types and function interfaces. Pass options in `CGPasses.td` can force target information consumed by this layer.

## Risks

ABI rules are target-sensitive; incorrect marshalling can break calls across Fortran runtime, C interop, or LLVM-generated functions. Integer extension rules are especially important for narrow arguments. Data layout and target features must reflect the true compilation target.

## Test/Build Signals

Build signals include available target-specific implementations for supported triples. Test signals include ABI lowering tests for complex values, derived types, character arguments, narrow integers, hidden return arguments, and forced target option behavior.
