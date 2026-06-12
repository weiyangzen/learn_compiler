# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/Allocatable.h

## Purpose
`Runtime/Allocatable.h` declares FIR builder entry points for generating Fortran runtime calls that manage allocatable descriptors. It covers move allocation, applying mold metadata, setting bounds, and performing runtime allocation.

## Important APIs/Data Structures
The exported APIs are `genMoveAlloc`, `genAllocatableApplyMold`, `genAllocatableSetBounds`, and `genAllocatableAllocate`. They operate on MLIR values representing descriptors, bounds, status flags, and error messages. `genMoveAlloc` returns an MLIR value, while the other helpers emit calls for side effects.

## Control Flow
Lowering code prepares descriptors and optional status/error operands, then calls these helpers to emit runtime calls. Mold application fills rank, bounds, cobounds, length parameters, and derived type information before allocation. Bounds are set one dimension at a time, and allocation is finally performed on the initialized descriptor.

## Dependencies
The header includes `mlir/IR/Value.h` and forward declares `mlir::Location` and `fir::FirOpBuilder`. The implementation is expected to depend on runtime symbol modeling through the broader FIR runtime builder infrastructure.

## Integration Points
These helpers integrate allocatable lowering, `MOVE_ALLOC`, ALLOCATE statement lowering, and descriptor setup paths. They pair naturally with `MutableBox.h`, which manages mutable descriptor storage around allocatable variables.

## Risks
Allocatable descriptors must be initialized, deallocated, and typed consistently before these calls. Wrong rank or mold metadata can lead to runtime descriptor corruption. Optional `STAT` and `ERRMSG` handling must match runtime expectations.

## Test/Build Signals
Tests should cover `MOVE_ALLOC`, allocation with mold/source-like metadata, explicit bounds, deferred length parameters, derived/polymorphic allocatables, and `STAT`/`ERRMSG`. Build failures indicate runtime API signature drift; runtime failures often appear as allocation status or descriptor shape errors.
