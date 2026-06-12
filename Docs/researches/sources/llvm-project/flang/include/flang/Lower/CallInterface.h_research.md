# Research: sources/llvm-project/flang/include/flang/Lower/CallInterface.h

## Purpose
This header defines utilities that compute FIR/MLIR call interfaces for Fortran procedures on both caller and callee sides. It translates procedure characteristics into function signatures, hidden arguments, result passing, and argument mapping metadata.

## Important APIs/Data Structures
`CallInterface<T>` is the shared CRTP base for `CallerInterface` and `CalleeInterface`. It defines `PassEntityBy`, `Property`, `FirPlaceHolder`, and `PassedEntity`. `CallerInterface` maps actual arguments to MLIR call input positions. `CalleeInterface` declares/creates the callee `func.func`, entry block, host association tuple, and dummy argument mappings.

## Control Flow
Construction runs `declare()` to characterize the procedure, determine the interface, and create or find the `mlir::func::FuncOp`. Caller construction then calls `mapPassedEntities()` and allocates the actual input vector. Users lower arguments separately and place values with `placeInput()` or `placeAddressAndLengthInput()` before retrieving `getInputs()`.

## Dependencies
The header depends on common references, evaluate procedure characteristics, MLIR func ops and modules, semantic symbols, and `AbstractConverter`. It forward-declares FIR procedure attribute types and host association support.

## Integration Points
Call lowering in `ConvertCall.h`, procedure designator lowering, variable mapping for call specification expressions, and function declaration helpers use this interface. Backend ABI behavior for character lengths, descriptors, VALUE, optional, allocatable, polymorphic, dummy procedures, and host associations flows through this contract.

## Risks
Fortran argument passing is subtle: hidden result arguments, character address/length pairs, descriptors, mutable boxes, sequence-associated descriptors, type-bound dispatch, procedure pointers, host association tuples, and alternate returns all affect interface shape. `getInputs()` fatal-errors if caller inputs are incomplete.

## Test/Build Signals
Tests should cover explicit and implicit interfaces, character results/arguments, optional and VALUE dummies, allocatable/pointer descriptors, dummy procedures, type-bound dispatch, procedure pointers, host-associated internal procedures, alternate returns, and result allocation/save behavior.
