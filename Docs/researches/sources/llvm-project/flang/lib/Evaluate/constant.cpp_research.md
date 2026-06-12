# Research: sources/llvm-project/flang/lib/Evaluate/constant.cpp

## Purpose

`constant.cpp` implements constant array bounds, element storage, reshaping, copying, character constant specialization, derived-type constant specialization, and component ordering for Flang evaluation.

## Important APIs and Data Structures

- `ConstantBounds` stores shape and lower bounds and converts subscripts to linear offsets.
- `TotalElementCount()`, `ValidateDimensionOrder()`, and `HasNegativeExtent()` validate and classify constant shapes.
- `ConstantBase<RESULT, ELEMENT>` provides shared shaped-value storage, equality, reshape, and copy logic.
- `Constant<T>` implements typed constants and element access.
- `Constant<TypeCategory::Character>` stores fixed-length character arrays in packed string storage.
- `Constant<SomeDerived>` stores `StructureConstructorValues` for derived-type constants.
- `ComponentCompare` orders derived-type components by ancestry and source position.

## Control Flow

`ConstantBounds` initializes lower bounds to one, adjusts zero-extent lower bounds, computes upper bounds, and increments subscripts in column-major order or a requested dimension order. Generic constants reshape by cycling through source values and copy elements by translating source and destination subscripts to offsets. Character constants pad or truncate strings to fixed length, implement substring extraction over all elements, and copy bytes directly when lengths match. Derived constants convert structure constructors into stored component-value maps and can recover scalar structure constructors.

## Dependencies

The file depends on Evaluate constant, expression, shape, tools, and type APIs. It uses semantic derived-type details for component ordering and structure constructor reconstruction, plus standard string and memory operations.

## Integration Points

Constant arrays are the value representation used by folding, initialization, shape inquiries, array constructors, and constant propagation. Character constant behavior feeds character folding and substring folding. Derived constants integrate with `StructureConstructor` lookup in `expression.cpp` and with initialization checking.

## Risks

Shape element counts can overflow, so callers must honor `TotalElementCount()` results. Lower-bound handling is subtle for zero extents and reshaped constants. Character constants use packed storage and byte copies; incorrect length accounting corrupts element boundaries. Component ordering must account for inherited components or derived-type constant equality and construction can become unstable.

## Test and Build Signals

Tests should cover scalar and array constants, reshaping with repeated source values, lower bounds, dimension-order copying, zero-sized arrays, negative extents, character padding/truncation/substrings, empty strings, and derived-type constants with parent components. Build signals include successful `INSTANTIATE_CONSTANT_TEMPLATES` expansion.
