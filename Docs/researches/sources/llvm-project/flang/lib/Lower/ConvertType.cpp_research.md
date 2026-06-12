# Research: sources/llvm-project/flang/lib/Lower/ConvertType.cpp

## Purpose

`ConvertType.cpp` translates Fortran semantic and evaluate types into FIR/MLIR types. It covers intrinsic scalar kinds, expression shapes, symbol attributes, procedure pointer types, allocatable/pointer wrapping, polymorphic wrapping, derived record construction, vector types, component iteration helpers, and relational predicate translation.

The file is deliberately type-only: a comment notes that it avoids using `FirOpBuilder` from `AbstractConverter` because FIR/MLIR type lowering may occur before a builder exists.

## Important APIs and Data Structures

- Intrinsic helpers `genRealType`, `genIntegerType`, `genLogicalType`, `genCharacterType`, `genComplexType`, and `genFIRType` map Fortran categories/kinds/length parameters to MLIR/FIR types.
- `TypeBuilderImpl` owns most translation logic. It lowers expression types, symbol types, variable types, derived types, vector types, shapes, and length parameters.
- Public APIs include `getFIRType`, `translateDerivedTypeToFIRType`, `translateSomeExprToFIRType`, `translateSymbolToFIRType`, `translateVariableToFIRType`, `convertReal`, `isDerivedTypeWithLenParameters`, and `TypeBuilder<T>::genType`.
- `ComponentReverseIterator` walks derived-type component lists from a current type toward parent components, supporting structure constructor lowering in the expression converter.
- `translateSignedRelational`, `translateUnsignedRelational`, and `translateFloatRelational` map Fortran relational operators to MLIR comparison predicates.

## Control Flow

Expression type lowering gets an `evaluate::DynamicType` when possible. Unlimited polymorphic expressions become `NoneType`; derived expressions call `genDerivedType`; intrinsic expressions call `genFIRType` after translating character length parameters. Shape comes from `evaluate::GetShape`; unknown ranked shapes become FIR sequence types with unknown extents, while assumed-rank expressions currently hit a TODO.

Typeless expression lowering handles BOZ as `NoneType`, null pointer as `ref<none>`, procedure designators as translated function signatures, and procedure refs as `NoneType`. Other unexpected typeless forms are fatal.

Symbol type lowering follows the ultimate symbol for most type properties, preserving the fact that volatile/asynchronous are not encoded in FIR types. Procedure pointers become `fir.boxproc`. Intrinsic, unlimited polymorphic, and derived symbols are translated to base types, then shaped with `fir::SequenceType` when `GetShape` provides rank information. Pointer symbols wrap in `fir::PointerType`, allocatables in `fir::HeapType`, polymorphic objects in `fir::ClassType`, and promoted heap/pointer variables use heap/pointer wrappers without Fortran allocatable/pointer box semantics.

Derived type lowering creates or reuses a `fir::RecordType` keyed by the mangled derived type name. It uses a construction stack to break recursive type cycles, marks `SEQUENCE` records, handles AIX `BIND(C)` packing by adding padding fields according to semantic offsets, lowers data components in declaration order, rejects parameterized derived type length parameters with TODO, finalizes the record, and registers runtime type information when a runtime derived type descriptor symbol exists.

## Dependencies

The file depends on common type-kind metadata, semantic symbols/scopes/type specs, PFT variables, call interface signature translation, mangling, support utilities, target triple detection, MLIR builtin/arithmetic types, FIR types, and `AbstractConverter` services such as folding context, current location, type construction stack, mangling, field-name mapping, and type-info registration.

It also depends on evaluate folding and shape analysis to fold integer lengths/extents and recover character lengths from expressions and symbols.

## Integration Points

- Expression lowering uses `TypeBuilder<T>::genType`, `translateSomeExprToFIRType`, `translateDerivedTypeToFIRType`, and `getFIRType` to choose HLFIR result element/sequence types.
- Procedure designator lowering uses signature translation through the call interface and procedure pointer symbol handling here.
- Derived record field names must match `AbstractConverter::getRecordTypeFieldName`, because designator and structure-constructor lowering later retrieve component fields from the generated `fir::RecordType`.
- `ComponentReverseIterator` is consumed by structure constructor lowering to walk inherited parent components.
- Relational predicate helpers are shared with expression operation lowering for integer, unsigned, and real comparisons.

## Risks

Unsupported or fragile areas include assumed-rank expression types, parameterized derived types and derived length parameters, vector element type combinations outside the implemented categories, invalid/unexpected intrinsic kind translation, missing symbol type specs, unknown character kinds, and signaling versus quiet NaN behavior for floating comparisons.

Derived type construction is sensitive to recursive references, component order, parent component layout, private/mangled names, and target-specific packing. AIX `BIND(C)` packing manually inserts padding fields based on semantic offsets, so target layout changes can break record ABI.

Character length handling deliberately folds designators for symbols to catch assumed-length named constants. Expression character lengths are usually unknown unless a function ref or foldable character expression provides a constant. This means type precision depends on front-end folding and can affect later HLFIR shape/type parameter generation.

## Test and Build Signals

Type tests should cover every intrinsic kind path for integer, unsigned, real, logical, character, and complex; character constants and function refs with known and unknown lengths; array shapes with constant and unknown extents; pointer, allocatable, polymorphic, unlimited polymorphic, and procedure pointer symbols; recursive derived types; sequence derived types; inherited components; vector derived type categories; and target-specific packed `BIND(C)` derived types.

IR tests should verify generated FIR types, including `fir.array`, `fir.char`, `fir.logical`, `fir.type`, `fir.class`, `fir.boxproc`, heap/pointer wrappers, and record field ordering. Predicate tests should check signed, unsigned, and floating relational mappings, including `NE` using unordered-not-equal for real comparisons.
