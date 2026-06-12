# Research: sources/llvm-project/flang/include/flang/Lower/ConvertExpr.h

## Purpose
This header declares FIR lowering entry points for `Fortran::evaluate::Expr` trees. It covers expression values, addresses, mutable boxes, array assignments, masked/explicit iteration spaces, temporaries, subroutine calls, and Cray pointer support.

## Important APIs/Data Structures
Key functions include `createSomeExtendedExpression`, `createSomeInitializerExpression`, `createSomeExtendedAddress`, `createInitializerAddress`, `createMutableBox`, `createBoxValue`, array assignment overloads, `createAnyMaskedArrayAssignment`, `createAllocatableArrayAssignment`, `createArrayOfPointerAssignment`, `createSomeArrayTempValue`, `createLazyArrayTempValue`, `createSomeArrayBox`, `createSubroutineCall`, and `addCrayPointerInst`.

## Control Flow
Expression lowering uses `AbstractConverter`, `SymMap`, and `StatementContext` to emit FIR operations and track cleanup. Array assignment flows evaluate LHS shape/load information, scan RHS scalar and array subparts, build loop nests and masks, then merge/copy results back. Initializer-specific paths avoid temporaries and stack-dependent code.

## Dependencies
The header depends on lowering support utilities, FIR box value and builder APIs, MLIR location/value, FIR allocation/array/shape ops, explicit and implicit iteration spaces, symbol maps, and statement contexts.

## Integration Points
`AbstractConverter` implementations call these helpers from `genExprAddr`, `genExprValue`, and statement lowering. Call lowering, variable lowering, HLFIR translation, and array semantics all depend on these entry points.

## Risks
Expression context matters: initializer lowering has stricter constraints than executable lowering. Array assignment must handle non-contiguity, overlap, masks, vector subscripts, allocatable reallocation, pointer arrays, and ragged temporaries. Cleanup must be attached to the correct statement context.

## Test/Build Signals
Tests should cover scalar values, addresses, initializers, mutable boxes, array assignments with overlaps and masks, allocatable array assignment, pointer arrays, array temporaries, subroutine alternate returns, and Cray pointer lowering.
