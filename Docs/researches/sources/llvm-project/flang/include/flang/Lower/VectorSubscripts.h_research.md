# Research: sources/llvm-project/flang/include/flang/Lower/VectorSubscripts.h

## Purpose
`VectorSubscripts.h` defines an internal lowered representation for designators containing vector subscripts, enabling custom element-wise processing while evaluating subscript expressions only once.

## Important APIs/Data Structures
- `VectorSubscriptBox` stores a lowered ranked base, lowered subscripts, component path, optional substring bounds, and element type.
- `LoweredVectorSubscript` stores the lowered vector and its index-typed size.
- `LoweredTriplet` stores index-typed lower, upper, and stride values.
- `LoweredSubscript` is a variant of scalar index, triplet, or vector subscript.
- `loopOverElements` and `loopOverElementsWhile` generate loops and invoke callbacks with element addresses.
- `genVectorSubscriptBox` lowers an evaluate expression into this representation.

## Control Flow
The representation separates base evaluation from later element iteration. Loop generation builds bounds in loop order, creates slices and element addresses, and invokes either a void callback or a callback that threads a boolean condition through while-style loops.

## Dependencies
The header depends on FIR `ExtendedValue`, FIR builder declarations, evaluate expression declarations, `AbstractConverter`, and `StatementContext`.

## Integration Points
Input I/O and other lowering paths that cannot use the general array expression framework can lower vector-subscripted designators once, then iterate over addresses. Cleanup from subscript evaluation is attached to the caller-provided statement context.

## Risks
Vector subscripts must not be re-evaluated inside generated loops. Correctly preserving component paths and substring bounds is necessary for nested designators. Loop order versus Fortran dimension order is explicitly distinguished and easy to mishandle.

## Test/Build Signals
Tests should cover vector subscripts in I/O, mixed scalar/triplet/vector subscripts, component paths after ranked references, substrings, conditional iteration, and side-effecting subscript expressions evaluated once.
