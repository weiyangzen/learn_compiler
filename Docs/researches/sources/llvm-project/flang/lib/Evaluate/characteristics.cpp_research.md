# Research: sources/llvm-project/flang/lib/Evaluate/characteristics.cpp

## Purpose

`characteristics.cpp` builds and compares Fortran procedure, dummy argument, function result, and type/shape characteristics. These characteristics drive interface compatibility checks, procedure pointer assignment, generic distinguishability, implicit-interface eligibility, and procedure overriding rules.

## Important APIs and Data Structures

- `TypeAndShape` captures dynamic type, shape, character length, corank, shape attributes, and sequence-association hints.
- `DummyDataObject`, `DummyProcedure`, and `AlternateReturn` model dummy argument variants.
- `DummyArgument` wraps dummy variants with name and passed-object metadata.
- `FunctionResult` models data results or procedure pointer results.
- `Procedure` models function/subroutine characteristics, attributes, dummy arguments, CUDA attributes, and implicit-interface state.
- `DistinguishUtils` implements generic distinguishability rules for procedures, operators, and assignments.

## Control Flow

Characterization starts from symbols, actual arguments, procedure designators, or procedure references and recursively resolves associations, procedure interfaces, bindings, generic specifics, dummy arguments, and function results. Type and shape data are folded and decorated with assumed-shape, deferred-shape, assumed-size, assumed-rank, corank, LEN, intent, CUDA, and other attributes. Compatibility methods compare types, ranks, shapes, intents, polymorphism, CUDA data attributes, dummy lists, result characteristics, and procedure attributes. Distinguishability applies Fortran generic resolution rules over dummy procedure counts, passed-object arguments, effective positions, names, TKR compatibility, optional arguments, unlimited polymorphism, and CUDA attributes.

## Dependencies

The file depends on Evaluate characteristics, folding, intrinsics, check-expression, tools, type support, parser messages, semantic scopes, symbols, and semantic helper predicates. It also uses LLVM raw streams for dumps and common indirection for procedure pointer result storage.

## Integration Points

Semantic call checking, generic resolution, procedure pointer assignment, type-bound procedure overriding, statement function checks, and specification-expression checks consume these characteristics. `Procedure::FromActuals()` synthesizes implicit-interface dummy characteristics from actual arguments. `CanBeCalledViaImplicitInterface()` and related routines bridge front-end semantic rules to caller-side ABI assumptions.

## Risks

This file encodes many standard constraints and extension hooks; small changes can affect overload resolution and interface compatibility widely. Recursive procedure characterization must detect cycles without suppressing legitimate forward references. Shape compatibility can return possible warnings when expressions are not provably equivalent, so diagnostic quality depends on folding and expression equivalence. CUDA, `IGNORE_TKR`, polymorphism, assumed-rank, and sequence association create subtle compatibility exceptions.

## Test and Build Signals

Tests should cover explicit and implicit interfaces, procedure pointers, intrinsic procedure arguments, generic distinguishability, type-bound override compatibility, elemental/pure/simple attributes, character result lengths, assumed-shape/rank/size dummies, alternate returns, CUDA attributes, `IGNORE_TKR`, recursive interface definitions, and shape warning paths. Build signals include successful instantiation of `Indirection<Procedure>` and all defaulted characteristic classes.
