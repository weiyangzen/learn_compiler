# Research: sources/llvm-project/flang/include/flang/Optimizer/HLFIR/HLFIRDialect.h

## Purpose
`HLFIRDialect.h` declares high-level Fortran IR dialect helpers for classifying Fortran entities, values, expressions, arrays, procedure pointers, polymorphic objects, masks, and shapes. It provides the public type utility layer around generated HLFIR dialect, enum, type, and attribute declarations.

## Important APIs/data structures
Important APIs include `isFortranVariableType`, character expression classifiers, `getFortranElementType`, `getFortranElementOrSequenceType`, `getExprType`, `isBoxAddressType`, `isBoxAddressOrValueType`, `isPolymorphicType`, `isFortranProcedurePointerType`, `isFortranPointerObjectType`, `isFortranProcedureValue`, `isFortranValueType`, `isFortranValue`, `isFortranEntity`, array/logical/numerical classifiers, `isMaskArgument`, `genExprShape`, `mayHaveAllocatableComponent`, and `isFortranIntegerScalarOrArrayObject`. Generated dialect pieces are included through `HLFIRDialect.h.inc`, `HLFIREnums.h.inc`, `HLFIRTypes.h.inc`, and `HLFIRAttributes.h.inc`.

## Control flow
Most inline helpers unwrap FIR reference, box, pass-by-reference, or sequence wrappers before testing the underlying type. `getFortranElementType` and `getFortranElementOrSequenceType` specially handle `hlfir::ExprType` and `fir::BoxCharType`. Non-inline declarations defer detailed checks and shape generation to implementation files.

## Dependencies
The file depends on FIR type utilities and MLIR dialect infrastructure. It uses generated HLFIR TableGen artifacts and FIR helpers such as `unwrapRefType`, `unwrapSequenceType`, and `dyn_cast_ptrEleTy`.

## Integration points
HLFIR ops, builders, passes, and type constraints use these predicates to validate operands and results. FIR-to-HLFIR and HLFIR-to-FIR lowering relies on these helpers to preserve Fortran entity semantics across memory and value forms.

## Risks
Predicate drift can make TableGen constraints accept invalid IR or reject valid Fortran cases. The note on `mayHaveAllocatableComponent` signals a layering risk: HLFIR helpers are needed by FIR type logic but cannot live there without a dependency cycle.

## Test/build signals
Build failures usually indicate generated include or FIR type API mismatches. IR verifier and pass tests should cover scalar/array expressions, boxes, character entities, procedure values, masks, polymorphic objects, and shape generation.
