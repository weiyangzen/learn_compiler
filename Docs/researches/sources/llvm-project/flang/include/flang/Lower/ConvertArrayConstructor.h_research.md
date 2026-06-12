# Research: sources/llvm-project/flang/include/flang/Lower/ConvertArrayConstructor.h

## Purpose
This header declares HLFIR lowering for `evaluate::ArrayConstructor<T>` expressions. It provides a templated builder entry point for every specific Fortran type.

## Important APIs/Data Structures
`ArrayConstructorBuilder<T>::gen()` lowers an array constructor at a location using `AbstractConverter`, the evaluate array constructor, `SymMap`, and `StatementContext`, returning `hlfir::EntityWithAttributes`. Extern template declarations are generated for all specific evaluate types.

## Control Flow
Callers instantiate the builder for the constructor result type and invoke `gen()`. The implementation lowers constructor values, implied-do constructs, temporaries, and cleanup through the supplied converter and statement context.

## Dependencies
The header depends on evaluate type definitions and HLFIR builder tools. It forward-declares `evaluate::ArrayConstructor`, `AbstractConverter`, `SymMap`, and `StatementContext`.

## Integration Points
Expression lowering to HLFIR calls this builder when it encounters array constructors. The returned HLFIR entity can later be translated to FIR extended values, boxed values, or assignment RHS values.

## Risks
Array constructors can contain implied-do variables, dynamic shapes, character/derived values, and cleanup needs. Template instantiation coverage must match evaluate supported types.

## Test/Build Signals
Tests should cover scalar and derived array constructors, implied-do constructors, character constructors, constructor use in assignments/calls, and HLFIR cleanup behavior.
