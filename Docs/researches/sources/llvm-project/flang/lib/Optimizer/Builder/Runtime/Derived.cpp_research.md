# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Runtime/Derived.cpp

## Purpose

This file emits runtime calls for derived-type lifecycle and type inquiry operations. It supports initialization, clone initialization, destruction, finalization, destruction without finalization, pointer nullification for derived types, and polymorphic type relationship inquiries.

## Important APIs/data structures

The main APIs are `genDerivedTypeInitialize`, `genDerivedTypeInitializeClone`, `genDerivedTypeDestroy`, `genDerivedTypeFinalize`, `genDerivedTypeDestroyWithoutFinalization`, `genNullifyDerivedType`, `genSameTypeAs`, and `genExtendsTypeOf`.

`genNullifyDerivedType` constructs a FIR type descriptor with `fir::TypeDescOp`, converts arguments to the runtime signature, passes rank, and uses a zero corank/attribute operand. Type inquiry helpers return runtime boolean values.

## Control flow

Lifecycle helpers fetch a runtime function, build arguments, optionally add source filename and line operands, and emit a call. `genNullifyDerivedType` is more manual: it creates a type descriptor for the declared record type, converts the descriptor box and type descriptor to runtime input types, appends rank and zero constants, then calls `PointerNullifyDerived`.

## Dependencies

The file depends on `Runtime/Derived.h`, `FIRBuilder.h`, `RTBuilder.h`, fatal error support, internal names, `flang/Runtime/derived-api.h`, and `flang/Runtime/pointer.h`.

## Integration points

Mutable-box allocation and disassociation use these helpers for derived-type initialization and polymorphic nullification. Assignment and finalization lowering use the lifecycle calls when descriptor-managed derived entities require runtime semantics.

## Risks

Skipping initialization or finalization for derived types with default initialization, allocatable components, or final procedures would be semantically wrong. `genNullifyDerivedType` must pass the declared type, not the previous dynamic type, for polymorphic pointer disassociation. Source location argument positions are runtime ABI-sensitive.

## Test/build signals

Tests should cover allocation/initialization of derived allocatables, finalization and destruction paths, pointer nullification for polymorphic derived pointers, and `SAME_TYPE_AS`/`EXTENDS_TYPE_OF`. Generated FIR should show the expected runtime symbols and type descriptor operands.
