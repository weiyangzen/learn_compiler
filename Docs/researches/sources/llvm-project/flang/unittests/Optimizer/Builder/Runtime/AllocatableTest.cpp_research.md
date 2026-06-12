# Research: sources/llvm-project/flang/unittests/Optimizer/Builder/Runtime/AllocatableTest.cpp

## Purpose
This GoogleTest validates runtime-call generation for allocatable `MOVE_ALLOC` lowering.

## Important APIs/Data Structures
- `fir::runtime::genMoveAlloc()` is the generator under test.
- `RuntimeCallTest` supplies the FIR builder, module, common MLIR types, and insertion point.
- `checkCallOpFromResultBox()` verifies the generated `fir.call`.
- Runtime descriptor constants are available from `flang/Runtime/descriptor-consts.h`.

## Control Flow
The test creates placeholder boxed values for destination, source, and error message plus a boolean indicating absence of `STAT`. It invokes `genMoveAlloc()` and verifies that the destination value leads to a call of `_FortranAMoveAlloc` with the expected argument count, including location arguments.

## Dependencies
The file includes `Runtime/Allocatable.h`, `RuntimeCallTestBase.h`, GoogleTest, and runtime descriptor constants. It depends on the shared runtime-call fixture for MLIR setup.

## Integration Points
This generator is used when lowering Fortran allocatable move semantics to runtime calls. The expected runtime symbol is part of the contract with the Flang runtime library.

## Risks
The test checks call shape, not runtime behavior or descriptor contents. Changes to optional `STAT`/`ERRMSG` handling or location-argument policy require synchronized test updates.

## Test/Build Signals
Built into `FlangOptimizerTests`. Passing confirms `MOVE_ALLOC` builder code emits the expected runtime call form.
