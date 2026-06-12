# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/FIRBuilder.h

## Purpose
`FIRBuilder.h` defines `fir::FirOpBuilder`, Flang's main extension of `mlir::OpBuilder` for constructing FIR/MLIR patterns. It also declares many `fir::factory` helpers for ExtendedValue inquiry, temporary creation, assignment, shape/length computation, descriptor manipulation, address-space queries, and source-location materialization.

## Important APIs/Data Structures
`FirOpBuilder` inherits from `mlir::OpBuilder` and `mlir::OpBuilder::Listener`. It owns a `KindMapping`, optional symbol table, fast-math flags, integer overflow flags, FP max/min behavior, a complex-division lowering flag, and lazy `DataLayout`. Major methods create constants, references, locals, temporaries, heap temporaries, globals, string literals, runtime functions, conversions, loads/stores, if/where support, absent arguments, LLVM stack save/restore, lifetime markers, and type information. Factory helpers include `readCharLen`, `readExtent`, `readBoxValue`, `createStringLiteral`, `genScalarAssignment`, `genRecordAssignment`, `computeExtent`, `genMaxWithZero`, C pointer extraction, `createBoxValue`, `elideExtentsAlreadyInType`, `deduceOptimalExtents`, `updateRuntimeExtentsForEmptyArrays`, and `getDescriptorWithNewBaseAddress`.

## Control Flow
Builder users create or copy a `FirOpBuilder` around an operation/module and then call specialized helpers while the MLIR insertion point is active. The listener hook `notifyOperationInserted` applies common attributes to newly created operations. Factory functions are mostly declaration-level service routines: they inspect `ExtendedValue` or FIR types, generate FIR/arith operations as needed, and return values for subsequent lowering.

## Dependencies
The header depends on FIR dialect ops/types/support, FIR context and kind mapping, Flang math options, MLIR builders/module/symbol table/data layout, and LLVM containers. Many declarations depend on `BoxValue`, `MutableBoxValue`, `AbstractArrayBox`, `SequenceType`, `GlobalOp`, `TypeInfoOp`, and `func::FuncOp`.

## Integration Points
This is a central integration surface for lowering, optimizer transformations, runtime-call builders, HLFIR tools, and intrinsic lowering. Other headers in this work item use it as their builder abstraction and rely on its conversion, temporary, symbol lookup, and runtime function creation APIs.

## Risks
The class sits on the hot path for nearly all FIR generation, so changes have broad blast radius. Risks include stale insertion points, incorrect common attributes, mismatch between Fortran kind mapping and MLIR types, address-space mistakes from data layout, descriptor metadata loss, and incorrect conversions for complex, character, volatile, polymorphic, or unsigned values.

## Test/Build Signals
Build signals include compile failures in many Flang lowering and optimizer files when method signatures change. Runtime/build tests should cover FIR/HLFIR generation for temporaries, globals, arrays, character values, polymorphic boxes, OpenMP alloca placement, fast-math attributes, and descriptor rewrites. FileCheck IR diffs are especially useful because most APIs emit MLIR directly.
