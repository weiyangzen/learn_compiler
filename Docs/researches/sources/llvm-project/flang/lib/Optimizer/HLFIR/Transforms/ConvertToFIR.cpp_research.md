# Research: sources/llvm-project/flang/lib/Optimizer/HLFIR/Transforms/ConvertToFIR.cpp

## Purpose

This file implements the `ConvertHLFIRtoFIR` pass, which removes the HLFIR dialect by rewriting selected high-level Fortran operations into FIR operations and runtime calls. It is the late cleanup boundary for HLFIR: expressions must already have been bufferized, and this pass turns remaining assignment, copy-in/copy-out, declaration, designator, null, extent, no-reassociation, and parent-component operations into lower-level FIR forms.

## Important APIs/Data Structures

The pass is built from `mlir::OpRewritePattern` specializations for `hlfir::AssignOp`, `CopyInOp`, `CopyOutOp`, `DeclareOp`, `DesignateOp`, `ParentComponentOp`, `NoReassocOp`, `NullOp`, and `GetExtentOp`. `hlfir::Entity` and `hlfir::translateToExtendedValue` are central adapters from HLFIR values to FIR extended values. `fir::FirOpBuilder` constructs FIR operations and runtime calls. `CopyInOpConversion::CopyInResult` carries the copied-in address and `wasCopied` boolean. The conversion uses FIR box operations such as `fir::EmboxOp`, `fir::ReboxOp`, `fir::ReboxAssumedRankOp`, `fir::BoxAddrOp`, `fir::ArrayCoorOp`, `fir::CoordinateOp`, `fir::SliceOp`, and `fir::DeclareOp`.

## Control Flow

`ConvertHLFIRtoFIR::runOnOperation` creates a pattern set, marks the entire HLFIR dialect illegal, and applies a partial conversion on the module. `AssignOpConversion` first rejects unbufferized `hlfir.expr` RHS values, translates both sides to FIR extended values, and chooses between inline scalar allocatable assignment, runtime allocatable assignment, runtime array or polymorphic temporary assignment, and scalar assignment through `fir::factory::genScalarAssignment`. `CopyInOpConversion` emits an `if` over contiguity and optional presence, returning either the original descriptor or a heap temporary filled by runtime assignment. `CopyOutOpConversion` conditionally calls the runtime to copy back or just destroy/deallocate a temporary. `DeclareOpConversion` creates `fir.declare`, propagates non-owned attributes, and materializes the HLFIR-facing base as a box, boxchar, or raw FIR value. `DesignateOpConversion` handles component selection, array element or section addressing, substrings, complex parts, slices, and box/raw-address result forms. The remaining small conversions map directly to FIR equivalents.

## Dependencies

The file depends on FIR builder utilities, HLFIR tools, mutable box helpers, FIR runtime builder entry points for assignment/inquiry, CUDA Fortran attributes, FIR dialect/type support, MLIR dialect conversion, and LLVM small sets. It relies on HLFIR helper functions such as `genVariableFirBaseShapeAndParams`, `genBounds`, `genLowerbounds`, and `getFortranElementType`.

## Integration Points

This pass integrates with the HLFIR pass pipeline after bufferization and intrinsic/assignment transformations. It creates runtime call signatures and therefore runs on `ModuleOp`. It preserves access-group metadata on scalar assignments and propagates selected attributes from `hlfir.declare` to `fir.declare`, which matters for consumers such as OpenACC. It is the bridge from HLFIR-specific variable/designator semantics into FIR operations consumed by later FIR and LLVM lowering.

## Risks

The most important precondition is that HLFIR expressions are already bufferized; otherwise `hlfir.assign` conversion emits an error. Several paths are deliberately incomplete, including pointer or allocatable `hlfir.designate` load and some parameterized derived type component cases, which call `TODO`. Runtime assignment is used conservatively for aliasing, arrays, polymorphism, finalization, and allocatable reallocation; changing this may affect Fortran assignment semantics. Designator conversion is especially sensitive to lower bounds, optional boxes, volatility, substring zero-based slice conventions, and component array slicing.

## Test/Build Signals

Build coverage comes from compiling this pass with FIR, HLFIR, CUDA attribute, and runtime builder headers. Runtime behavior should be tested with HLFIR-to-FIR conversion cases for scalar and array assignment, allocatable assignment variants, optional copy-in/copy-out, declarations with boxes and boxchars, component and substring designators, complex part references, parent components, nulls, and extent extraction from lowered shapes. Negative tests should verify the unbufferized-expression diagnostic and known `TODO` boundaries.
