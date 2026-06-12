# Research: sources/llvm-project/flang/lib/Optimizer/OpenMP/Support/FIROpenMPOpsInterfaces.cpp

## Purpose

`FIROpenMPOpsInterfaces.cpp` attaches FIR operation movement interface models to selected OpenMP dialect operations. These models tell FIR transformations whether operations may be moved into or out of OpenMP regions.

## Important APIs and Data Structures

- `OperationMoveModel<OP>` is specialized for OpenMP operation groups.
- `OMP_LOOP_WRAPPER_OPS` receive a conservative model that disallows movement from descendants into the wrapper and movement out of the wrapper.
- `OMP_OUTLINEABLE_OPS` receive a model that allows movement from descendants into the outlineable operation but disallows movement out of it.
- `attachInterfaces<Ts...>()` attaches the external model to each operation type.
- `fir::omp::registerOpInterfacesExtensions(DialectRegistry &)` registers the OpenMP dialect extension.

## Control Flow

When the OpenMP dialect is loaded, the registered extension attaches `fir::OperationMoveOpInterface` external models to all operations in the loop-wrapper and outlineable operation sets. Later FIR transforms can query the interface and receive movement policy answers without the OpenMP dialect owning FIR-specific code.

## Dependencies

The file depends on `FIROperationMoveOpInterface`, OpenMP extension registration declarations, and the MLIR OpenMP dialect. It also uses C++ type-trait helpers to specialize models by operation group.

## Integration Points

`RegisterOpenMPExtensions.cpp` invokes `registerOpInterfacesExtensions()` through `registerOpenMPExtensions()`. FIR transformations that hoist, sink, or otherwise relocate operations integrate through `OperationMoveOpInterface` rather than hard-coding OpenMP op classes.

## Risks

The loop-wrapper model is intentionally conservative; it may prevent legal movement and miss optimization opportunities. The outlineable model allows movement into OpenMP regions but never out, which protects outlining semantics but can affect transformations that expect symmetric movement. The operation-group macros must stay current with OpenMP dialect definitions.

## Test and Build Signals

Build signals include successful attachment of external models for the macro-expanded OpenMP op sets. Tests should query `OperationMoveOpInterface` on loop-wrapper and outlineable ops and verify the expected movement decisions, especially when FIR transformations attempt to move operations across OpenMP region boundaries.
