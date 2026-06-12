# Research: sources/llvm-project/flang/include/flang/Lower/ConvertType.h

## Purpose
This header declares the central type conversion API from frontend type/category/kind/attribute information to FIR/MLIR types. It is intended as the single point of truth for lowering type conversions.

## Important APIs/Data Structures
Important functions include `getFIRType`, `translateDerivedTypeToFIRType`, `translateSomeExprToFIRType`, `translateSymbolToFIRType`, `translateVariableToFIRType`, `convertReal`, `isDerivedTypeWithLenParameters`, relational predicate translators, and `TypeBuilder<T>::genType()`. `ComponentReverseIterator` helps iterate derived type components in reverse across parent types for structure constructor lowering.

## Control Flow
Lowering calls category/kind conversion for intrinsic types, derived type translation for semantic derived specs, expression/symbol/variable translation for higher-level inputs, and relational translator helpers when generating MLIR comparisons. `ComponentReverseIterator` searches component names and can advance to parent type components.

## Dependencies
The header depends on evaluate type definitions, Fortran support enums, MLIR arith predicates and builtin types, semantic symbols/derived type specs/details/scopes, parser char blocks, and `AbstractConverter`.

## Integration Points
`AbstractConverter::genType()` implementations delegate here. Expression, variable, call, constant, and derived type lowering rely on these APIs for FIR type consistency. Relational operation lowering uses the predicate translators.

## Risks
The file's own comments emphasize avoiding ad hoc type conversions elsewhere. Derived type recursion and length parameters require careful use of converter type construction stacks. Relational predicate mapping must match signed, unsigned, and floating semantics.

## Test/Build Signals
Tests should cover intrinsic kinds, disabled/unsupported real kinds, character lengths, derived types with parents and length parameters, function result type builders, symbol/variable translation, and signed/unsigned/float relational lowering.
