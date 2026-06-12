# Research: sources/llvm-project/flang/include/flang/Evaluate/type.h

## Purpose
This header models Fortran intrinsic and derived types for the evaluation library. It maps Fortran type categories and KIND parameters onto C++ value representations and provides dynamic type metadata used by expression analysis, folding, interoperability checks, and lowering.

## Important APIs/Data Structures
`DynamicType` stores category, kind, character length information, and derived type spec pointers, including special encodings for typeless intrinsic arguments, `CLASS(*)`, and `TYPE(*)`. `Type<Category, Kind>` specializations define scalar representations for integers, unsigned integers, reals, complex, characters, and logicals. Tuple aliases such as `AllIntrinsicTypes`, `NumericTypes`, `SomeCategory`, and `AllTypes` enumerate supported type families. `SomeKind<Derived>` represents generic derived-type values.

## Control Flow
Most behavior is declarative and template-driven. `DynamicType::From(...)` overloads extract type metadata from semantic declarations, symbols, optionals, or other objects with `GetType()`. Compatibility and equivalence helpers compare kind, length, derived type identity, polymorphism, and sequence/BIND(C) structural cases. Macro families such as `FOR_EACH_SPECIFIC_TYPE` drive explicit template instantiation in implementation files.

## Dependencies
The header depends on evaluate scalar value types (`integer.h`, `real.h`, `complex.h`, `logical.h`), common type-kind utilities, semantic `DeclTypeSpec`/`DerivedTypeSpec`/`ParamValue`, and language feature controls. It forward-declares semantic descriptor queries used when deciding whether a symbol requires descriptors.

## Integration Points
Expression classes use these types as template parameters and scalar aliases. Lowering consumes `DynamicType`, `SomeExpr`, and category/kind information to construct FIR/MLIR types. Semantic checks use `IsTkCompatibleWith`, `ExtendsTypeOf`, `SameTypeAs`, and interoperability helpers for language rules.

## Risks
Kind validity is enforced with `CHECK`, so bad category/kind combinations are hard failures. Character length is intentionally limited in `DynamicType`; nonconstant lengths must be recovered elsewhere, and stale parameter references are avoided via `DropNonConstantCharacterLength()`. Compatibility operations are subtle because Fortran type-kind-length compatibility is not always reflexive.

## Test/Build Signals
Template instantiation coverage for every supported type kind is a key build signal. Tests should cover character length compatibility, polymorphic/unlimited/assumed type cases, derived type equivalence, interoperability, CUDA intrinsic type checks, and selected kind/type conversions.
