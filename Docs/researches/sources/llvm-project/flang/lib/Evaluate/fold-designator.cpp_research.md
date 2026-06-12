# Research: sources/llvm-project/flang/lib/Evaluate/fold-designator.cpp

## Purpose

`fold-designator.cpp` maps constant designators to byte offsets within symbols and reconstructs designators from offsets. It supports static initialization, DATA-like addressing, constant object pointers, components, arrays, complex parts, character substrings, and procedure pointers.

## Important APIs and Data Structures

- `OffsetSymbol` records a base symbol, byte offset, and element size.
- `DesignatorFolder::FoldDesignator()` overloads handle symbols, array refs, components, complex parts, data refs, named entities, coarrays, and procedure designators.
- `OffsetToArrayRef()`, `OffsetToUniqueComponent()`, `OffsetToDataRef()`, and `OffsetToDesignator()` reconstruct expression designators from byte offsets.
- `ConstantObjectPointer::From()` builds a pointer descriptor with element size and dimension strides.

## Control Flow

Forward folding computes offsets by combining base symbol layout, constant extents, lower bounds, element sizes, array subscripts, triplets, vector subscripts, component offsets, and complex-part halves. It records empty or out-of-range states when the requested element does not exist or a folded subscript is invalid. Reverse reconstruction starts from a symbol and offset, builds array subscripts when shape is known, descends into a unique derived-type component when possible, and then adds complex-part or substring selectors for partial-object offsets. `ConstantObjectPointer::From()` iterates all constant elements, verifies consistent base symbol and element size, and derives per-dimension byte strides.

## Dependencies

The file depends on `flang/Evaluate/fold-designator.h` and semantic tools. It relies on folding, shape, lower-bound, extent, dynamic type, size-in-bytes, constant element count, and designator extraction helpers declared in related Evaluate headers.

## Integration Points

Static initialization, pointer initialization, DATA object processing, and constant-address lowering use these offset/designator conversions. It connects semantic symbol layout offsets with Evaluate expression designators. Procedure pointer symbols and components are reconstructed as `ProcedureDesignator` expressions when appropriate.

## Risks

Offset math is sensitive to target byte sizes, character kind widths, complex part layout, derived component offsets, array lower bounds, and column-major ordering. Reverse mapping to components is only safe when an offset maps to a unique component; overlapping storage or recovery states must return unknown. Coarray refs deliberately do not fold here. The `ConstantObjectPointer::From()` stride check uses derived byte strides and must handle rank and singleton dimensions carefully.

## Test and Build Signals

Tests should cover scalar symbols, arrays with nondefault lower bounds, triplets, vector subscripts, empty sections, out-of-range subscripts, components, parent components, complex real/imaginary parts, character substrings, procedure pointers, allocatable and pointer exceptions, and reconstruction from offsets. Static initializer and DATA tests are the strongest integration signals.
