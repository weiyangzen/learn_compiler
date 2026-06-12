# Research: sources/llvm-project/libcxx/include/__mdspan/layout_left.h

## Purpose
Implements `layout_left::mapping`, the column-major mdspan layout policy.

## Important APIs/Data Structures
Defines mapping aliases, constructors from extents and compatible mappings, `extents`, `required_span_size`, `operator()`, uniqueness/exhaustiveness/stridedness predicates, `stride`, and equality.

## Control Flow
Construction stores extents and checks required span size representability. Index mapping computes offsets with leftmost index varying fastest. Stride computation multiplies extents of lower-ranked dimensions according to layout-left rules.

## Dependencies
Uses `extents`, `addressof`, common/constructibility/convertibility traits, integer sequences, `array`, and assertions.

## Integration Points
Used by `mdspan` as one of the standard layout policies and convertible to/from other mapping types when constraints permit.

## Risks
Offset and stride formulas must match column-major semantics exactly. Overflow in span-size calculations can lead to under-allocated storage being treated as valid.

## Test/Build Signals
Tests should cover rank zero, rank one, multidimensional offsets, strides, required span size, mapping conversion, equality, and overflow assertions.
