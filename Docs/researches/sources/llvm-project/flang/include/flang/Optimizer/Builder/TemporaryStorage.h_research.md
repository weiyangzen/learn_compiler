# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/TemporaryStorage.h

## Purpose

`TemporaryStorage.h` defines a set of HLFIR/FIR temporary-storage abstractions for values, variables, addresses, shapes, and array-constructor-like sequences whose final size or dynamic properties may not be statically uniform.

## Important APIs and Data Structures

Key types are `Counter`, `HomogeneousScalarStack`, `ArrayTemp`, `SimpleCopy`, `SSARegister`, `AnyValueStack`, `AnyVariableStack`, `AnyAddressStack`, `AnyVectorSubscriptStack`, and the variant wrapper `TemporaryStorage`. The common API is `pushValue`, `resetFetchPosition`, `fetch`, `destroy`, and `canBeFetchedAfterPush`. `HomogeneousScalarStack` stores known homogeneous scalar sequences inline; `ArrayTemp` indexes multidimensional storage directly by loop indices; `AnyValueStack` and `AnyVariableStack` use runtime-managed opaque storage.

## Control Flow

Callers construct the storage kind that matches the lowered expression, push values during construct execution, reset fetch state when needed, fetch values later, and finally destroy backing storage. `TemporaryStorage` forwards calls through `std::visit`, special-casing `ArrayTemp` because it needs index operands.

## Dependencies

The header depends on `flang/Common/idioms.h`, HLFIR operations, FIR sequence types, MLIR values, LLVM containers, `std::variant`, `std::optional`, and runtime-backed storage implementations defined elsewhere.

## Integration Points

This file is used by lowering for array constructors, `FORALL`, `WHERE`, vector subscripts, temporary descriptor preservation, and expression materialization. It bridges HLFIR entities, FIR builder allocation, and runtime stacks for dynamic entities.

## Risks

The selected storage kind must match loop structure and value lifetime. `Counter` may be memory-backed or SSA-backed, and SSA counters cannot count through loops. Fetch-after-push behavior differs by implementation. Runtime-backed stacks must preserve dynamic type, bounds, type parameters, and address identity without leaking opaque cookies.

## Test/Build Signals

Build signals include successful compilation of all variant alternatives and users of `std::visit` dispatch. Test signals include array constructors with and without implied-do loops, dynamic character lengths, polymorphic or descriptor values, vector-subscripted entities, heap and stack allocation modes, and constructs that fetch immediately after pushing where supported.
