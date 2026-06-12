# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Runtime/ArrayConstructor.cpp

## Purpose

This file builds runtime calls used to manage descriptor-backed array constructor vectors. It allocates a temporary runtime cookie, initializes it, and emits calls to push boxed values or simple scalar addresses into the constructor sequence.

## Important APIs/data structures

The main APIs are `genInitArrayConstructorVector`, `genPushArrayConstructorValue`, and `genPushArrayConstructorSimpleScalar`. The file specializes `fir::runtime::getModel<Fortran::runtime::ArrayConstructorVector &>()` to model the runtime cookie as `void *`.

The cookie storage uses `MaxArrayConstructorVectorSizeInBytes` and `MaxArrayConstructorVectorAlignInBytes` from the runtime constants header to create a conservative FIR sequence temporary.

## Control flow

Initialization computes a suitably aligned local sequence type, creates a temporary named `.rt.arrayctor.vector`, converts it to the runtime function's expected first argument type, adds destination box, value-length-parameter flag, and source location operands, then calls `InitArrayConstructorVector`. Push helpers fetch the appropriate runtime function and call it with the cookie plus source box or source address.

## Dependencies

The file depends on `Runtime/ArrayConstructor.h`, `FIRBuilder.h`, `RTBuilder.h`, and `flang/Runtime/array-constructor-consts.h`.

## Integration points

Array constructor lowering uses this file when a constructor cannot be fully expanded at compile time and needs runtime-managed temporary collection. The returned cookie is passed through subsequent push calls and eventually interpreted by the runtime.

## Risks

The local cookie layout must remain large and aligned enough for `ArrayConstructorVector`; the comment notes that runtime build checks verify this. If runtime signatures change, the conversion of cookie storage and source location argument indices must be updated. Push helpers assume the caller already prepared compatible descriptors or scalar addresses.

## Test/build signals

Tests should cover constructors containing descriptor values, simple scalar elements, character elements with value length parameters, and larger dynamic constructors. Build signals include compatibility with runtime constants and MLIR verification of the temporary sequence and call signatures.
