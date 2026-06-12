# Research: sources/llvm-project/flang/lib/Evaluate/type.cpp

## Purpose

`type.cpp` implements dynamic type representation and compatibility logic for Flang evaluation, along with semantic descriptor predicates. It answers whether symbols need runtime descriptors, measures type size/alignment, compares derived types and type parameters, constructs `DynamicType` values from semantic type specs, and supports selected character kind and interoperability checks.

## Important APIs and Data Structures

- In `Fortran::semantics`, `IsDescriptor()` and `IsPassedViaDescriptor()` classify symbols and dummy arguments that need descriptor passing.
- `DynamicType` stores intrinsic category/kind, character length state, derived type spec pointer, and polymorphic/unlimited/assumed-type state.
- `DynamicType` APIs include equality, `GetCharLength()`, `GetAlignment()`, `MeasureSizeInBytes()`, `IsAssumedLengthCharacter()`, `IsNonConstantLengthCharacter()`, `RequiresDescriptor()`, `HasDeferredTypeParameter()`, `IsEquivalentTo()`, `IsTkCompatibleWith()`, `IsTkLenCompatibleWith()`, `SameTypeAs()`, `ExtendsTypeOf()`, `From()`, `ResultTypeForMultiply()`, and `DropNonConstantCharacterLength()`.
- Derived-type helpers include `GetDerivedTypeSpec()`, `GetParentTypeSpec()`, `AreSameDerivedType*()`, and internal component/type-parameter comparison routines.
- Other exported utilities include `SelectedCharKind()`, `ComparisonType()`, `IsInteroperableIntrinsicType()`, and `IsCUDAIntrinsicType()`.

## Control Flow

Descriptor classification first maps semantic declaration types to dynamic types and checks assumed rank, allocatable/pointer attributes, nonconstant bounds, polymorphism, nonconstant character length, and nonconstant derived length parameters. `IsPassedViaDescriptor()` then applies ABI exceptions such as assumed-size arrays and explicit-shape dummy objects with character handling.

Dynamic type construction from `DeclTypeSpec` distinguishes intrinsic, derived, class-derived, `CLASS(*)`, and `TYPE(*)`. Character types preserve known length when possible or retain a pointer to the semantic `ParamValue`. Size measurement uses target byte-size tables for intrinsic categories, multiplies character byte size by length when known, and uses semantic scope layout for non-polymorphic derived types.

Derived type comparison follows Fortran type identity rules. It compares type parameter sets, module/private context, `SEQUENCE`/`BIND(C)`, component declaration order, attributes, offsets/sizes when known, component types, and recursively referenced derived types while guarding against recursion with an in-progress pair set. Compatibility then extends this same-type relation through parent type specs when polymorphism allows it.

## Dependencies

The file depends on evaluator type/expression/fold/target headers, parser character normalization, semantic scopes/symbols/tools/types, common idioms/type-kind helpers, and standard set/string/optional facilities. It relies on semantic layout fields such as scope size/alignment and symbol offsets.

## Integration Points

`DynamicType` is used by expression construction, conversion, characteristic comparison, descriptor inquiries, interoperability checks, folding, and lowering decisions. `shape.cpp` uses type size measurement for `TRANSFER`; `tools.cpp` uses compatibility in conversions and procedure checks; semantic code uses the descriptor predicates to determine runtime representation and argument passing.

## Risks

Descriptor classification is ABI-sensitive and has special cases for dummy explicit-shape objects, assumed-size arrays, characters, allocatables, and pointers. Derived type sameness depends on module naming, private attributes, sequence/BIND(C) requirements, declaration order, and recursive component graphs. Character length may be known, assumed, deferred, nonconstant, or represented by a semantic parameter pointer; losing that distinction changes descriptor and compatibility behavior. `SameTypeAs()` and `ExtendsTypeOf()` can return unknown, not just true/false.

## Test and Build Signals

Build signals are successful compilation of `FortranEvaluate` and semantic descriptor users. Behavioral signals include correct descriptor decisions for polymorphic, assumed-rank, nonconstant-bound, pointer/allocatable, and character objects; correct `SAME_TYPE_AS` and `EXTENDS_TYPE_OF` folding; correct derived type compatibility across inheritance and modules; correct size/alignment measurement; selected character kind results; C interoperability decisions; and CUDA intrinsic type acceptance.
