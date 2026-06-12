# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/ArrayConstructor.h

## Purpose
`Runtime/ArrayConstructor.h` declares helpers for generating runtime calls that build array constructor vectors. It abstracts creation of a temporary constructor accumulator and pushing boxed values or simple scalars into it.

## Important APIs/Data Structures
The APIs are `genInitArrayConstructorVector`, `genPushArrayConstructorValue`, and `genPushArrayConstructorSimpleScalar`. They use opaque MLIR values for the constructor vector, destination/result box, source box, scalar address, and the flag controlling value length parameter use.

## Control Flow
Lowering initializes an array constructor vector with the target box and length-parameter mode, then emits one push call per constructor element or implied-do contribution. Boxed values use `genPushArrayConstructorValue`; simple scalar addresses use `genPushArrayConstructorSimpleScalar`.

## Dependencies
The header forward declares `mlir::Value`, `mlir::Location`, and `fir::FirOpBuilder`. Runtime function declarations and exact descriptor layouts are hidden behind implementation files.

## Integration Points
This API is consumed by lowering of Fortran array constructors, especially cases that cannot be fully expanded inline and need runtime accumulation. It connects expression lowering with descriptor-backed runtime support.

## Risks
Constructor element shape, scalar-vs-box choice, and length parameter policy must match the target result descriptor. Incorrect push ordering or descriptor lifetime can produce malformed constructor results.

## Test/Build Signals
Useful tests include array constructors with scalars, arrays, character or derived type length parameters, implied-do loops, and mixed constructor sources. FileCheck should show correct runtime initialization and push calls.
