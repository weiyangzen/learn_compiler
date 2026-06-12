# Research: sources/llvm-project/flang/include/flang/Evaluate/fold-designator.h

## Purpose
This header declares compile-time folding of Fortran designators into byte ranges and pointer descriptor initializers. It is used primarily for DATA statement objects and initial pointer targets.

## Important APIs/data structures
`OffsetSymbol` identifies a byte interval relative to a base `Symbol`, with offset and size mutation helpers.

`DesignatorFolder` walks expressions/designators and attempts to resolve them to `OffsetSymbol` instances. It tracks the zero-based element number for array sections plus `isEmpty` and `isOutOfRange` status. Overloads handle symbols, array refs, components, complex parts, substrings, data refs, named entities, coarrays, and procedure designators.

`OffsetToDesignator` reconstructs an expression designator from a symbol plus byte offset and size. `ConstantObjectPointer` extends `OffsetSymbol` with per-dimension byte stride and extent for descriptor initialization.

## Control flow
`FoldDesignator(const Expr<T>&)` visits the expression variant and dispatches to overloads. The character-designator specialization handles substrings by folding the parent data reference, computing lower/upper bounds with `ToInt64`, adjusting byte offset by `KIND * (start - 1)`, and setting substring byte size.

## Dependencies
The header depends on `common.h`, `expression.h`, `fold.h`, `shape.h`, `type.h`, and `variable.h`.

## Integration points
DATA initialization uses folded designators to map variables into initial-image byte ranges. Pointer initialization uses `ConstantObjectPointer::From`, after callers validate with initial data target checks outside this header.

## Risks
Vector-valued subscripts cannot fold into pointer descriptors. Offset computations depend on compile-time sizes, folded bounds, and kind byte counts. Out-of-range status is side-channel state, so callers must inspect it after attempted folding.

## Test/build signals
Tests should cover scalar variables, array sections, components, substrings with omitted upper bounds, empty ranges, coarray/procedure cases, reverse reconstruction, and rejected vector subscript pointer targets.
