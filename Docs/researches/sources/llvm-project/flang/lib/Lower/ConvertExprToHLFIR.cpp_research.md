# Research: sources/llvm-project/flang/lib/Lower/ConvertExprToHLFIR.cpp

## Purpose

`ConvertExprToHLFIR.cpp` lowers Fortran `evaluate` expression trees and designators into HLFIR/FIR entities. It is the main bridge from typed front-end expressions to HLFIR values, variables, boxes, addresses, mutable boxes, vector-subscript address regions, and cleanup-managed temporaries.

The file handles two broad jobs: designator lowering through `HlfirDesignatorBuilder`, and expression/value lowering through `HlfirBuilder`. Public `Fortran::lower` wrappers expose those results as `hlfir::EntityWithAttributes`, `fir::ExtendedValue`, `fir::MutableBoxValue`, or `hlfir::ElementalAddrOp`.

## Important APIs and Data Structures

- `HlfirDesignatorBuilder` lowers `evaluate::Designator`, `NamedEntity`, `DataRef`, symbols, components, substrings, array refs, and complex parts to HLFIR variables or vector-subscript elemental address regions.
- `HlfirDesignatorBuilder::PartInfo` is the central accumulator for a part reference. It carries the base entity, component name and shape, subscripts, complex-part selector, result shape, type parameters, and substring bounds consumed by `hlfir::DesignateOp`.
- `HlfirBuilder` lowers general `evaluate::Expr<T>` nodes. It recognizes expression overrides, constants, procedure refs, function refs, array constructors, unary/binary operations, descriptor inquiries, conditional expressions, implied-do indices, and structure constructors.
- `BinaryOp<T>` and `UnaryOp<T>` template specializations map typed front-end operations to MLIR/FIR/HLFIR operations such as `arith::AddIOp`, `fir::AddcOp`, `fir::genPow`, `hlfir::CmpCharOp`, `fir::LogicalAndOp`, `hlfir::ConcatOp`, `hlfir::SetLengthOp`, and conversion helpers.
- Public wrappers include `convertExprToHLFIR`, `convertExprToBox`, `convertExprToAddress`, `convertExprToValue`, `convertDataRefToValue`, `convertExprToMutableBox`, `convertVectorSubscriptedExprToElementalAddr`, and `genVectorSubscriptedDesignatorFirstElementAddress`.

## Control Flow

Designator lowering starts by unwrapping typed designator variants in `genDesignatorExpr` or direct `gen(...)` overloads. Leaf symbols normally come from `SymMap` variable definitions; components and array refs build `PartInfo`, derive result shapes/type parameters, then emit a single `hlfir.designate` per part reference. Pointer and allocatable bases are dereferenced when a following reference designates their target.

Array refs compute explicit subscripts, triplets, implicit bounds, result extents, and result sequence types. Vector subscripts switch to `hlfir.elemental_addr`: the builder creates an elemental address region, maps vector/triplet subscripts to scalar element positions using one-based region indices, continues lowering subsequent designator parts inside the region, and finally either returns the address region or clones it into an `hlfir.elemental` value for read contexts.

Expression lowering dispatches through `HlfirBuilder::gen`. Scalars are usually lowered directly; ranked elemental unary/binary operations create `hlfir.elemental` with a kernel that extracts each operand element, loads trivial scalar values, performs the operation, and registers a `hlfir.destroy` cleanup in the `StatementContext`. Parentheses may emit `hlfir.as_expr` for variables or `hlfir.no_reassoc` for values, and lowering options may temporarily clear fast-math reassociation.

Conditional expressions are lowered lazily. Trivial scalar conditionals use `fir.if` SSA results. Character, array, polymorphic, and non-trivial results use temporaries or allocatable temporaries and assign only the chosen branch. Structure constructors allocate a record temporary, initialize derived-type components, designate parent/component paths, assign component values, special-case pointer/procedure-pointer/allocatable components, and attach cleanup for allocatable members.

## Dependencies

This file depends heavily on Flang lowering and optimizer helpers: `AbstractConverter`, `SymMap`, `StatementContext`, `ConvertCall`, `ConvertConstant`, `ConvertArrayConstructor`, `ConvertProcedureDesignator`, `ConvertType`, `ConvertVariable`, allocatable support, call interfaces, FIR/HLFIR builders, complex helpers, mutable boxes, derived runtime helpers, pointer runtime helpers, FIR attributes, and HLFIR ops.

It also uses evaluate APIs for expression forms, shape and folding queries, symbol collection, designator analysis, and contiguity checks. MLIR dependencies include IR mapping, arithmetic/complex ops, type switching, and insertion point management.

## Integration Points

- Call lowering enters through `convertCallToHLFIR` for `ProcedureRef` and `FunctionRef`.
- Type lowering enters through `TypeBuilder<T>::genType`, `translateSomeExprToFIRType`, `translateDerivedTypeToFIRType`, and `getFIRType`.
- Symbol lookup and implied-do bindings come from `SymMap`; expression override support comes from `AbstractConverter::getExprOverrides`.
- Cleanup ownership is coordinated through `StatementContext`, especially for elemental temporaries, conversions to boxes/addresses/values, and allocatable conditional temporaries.
- HLFIR/FIR conversion helpers (`hlfir::convertToBox`, `hlfir::convertToAddress`, `hlfir::convertToValue`, `translateToExtendedValue`) define the boundary from HLFIR entities back to legacy FIR extended values.
- Runtime integration appears for derived-type initialization/destruction, pointer association, allocation tests, and complex division when configured for runtime lowering.

## Risks

The file has many explicit unsupported or fragile areas: coarray references, type parameter inquiries, descriptor stride inquiry, some vector-subscript cleanup regions, PDT-derived designators/constructors/components, automatic character components in PDTs or structure constructors, array component shapes depending on length parameters, static data object substrings for character kind greater than one, and unknown symbol lowering.

Shape and type correctness are high risk because `PartInfo` must preserve exactly one ranked part, correct lower-bound information, dynamic character lengths, volatility, polymorphism, and contiguity. Vector-subscript lowering is especially sensitive to insertion-point changes, cleanup propagation, and the distinction between read values and writable elemental addresses. Structure constructors are also sensitive because pointer, allocatable, procedure pointer, inherited components, and derived-type initialization/destruction each follow different rules.

Several paths rely on assertions or fatal errors for invariants such as known component fields, mapped dummy procedures, valid array operand shapes, expected mutable boxes, and successful call lowering. Complex division has a configuration-dependent runtime path because direct MLIR lowering is noted as having ABI concerns.

## Test and Build Signals

Build signals include broad dependencies on HLFIR/FIR dialect ops, MLIR arithmetic/complex ops, and template instantiation over front-end expression variants; compile failures will often indicate changed evaluate node shapes, missing operation specializations, or changed HLFIR op signatures.

Good test coverage should exercise scalar and array arithmetic, protected parentheses, character concatenation and length setting, logical and relational operations, function/procedure calls, constants, BOZ literals used through bit intrinsics, descriptor inquiries, substrings, complex parts, pointer/allocatable designators, component references through parent types, vector subscripts in read and assignment-like contexts, conditional expressions, and structure constructors with pointer/allocatable/procedure-pointer components.

Negative or expected-failure signals should cover the TODO paths listed above, especially coarrays, PDT length parameters, descriptor stride, and vector-subscript cleanup regions. Since many temporaries are cleaned through `StatementContext`, tests should inspect generated IR for matching `hlfir.destroy` or deallocation cleanup where expression results allocate storage.
