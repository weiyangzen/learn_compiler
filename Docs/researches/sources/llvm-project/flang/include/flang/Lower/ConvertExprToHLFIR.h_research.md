# Research: sources/llvm-project/flang/include/flang/Lower/ConvertExprToHLFIR.h

## Purpose
This header declares HLFIR-first lowering helpers for evaluate expressions and conversions from HLFIR entities to FIR extended values, boxes, addresses, and values.

## Important APIs/Data Structures
`convertExprToHLFIR()` returns `hlfir::EntityWithAttributes`. Conversion helpers include `translateToExtendedValue`, `convertExprToBox`, `convertToBox`, `convertExprToAddress`, `convertToAddress`, `convertExprToValue`, `convertToValue`, `convertDataRefToValue`, `convertExprToMutableBox`, `convertVectorSubscriptedExprToElementalAddr`, and `genVectorSubscriptedDesignatorFirstElementAddress`.

## Control Flow
Callers lower an evaluate expression to HLFIR, then translate as needed for legacy FIR consumers. `translateToExtendedValue()` attaches HLFIR-generated cleanup to the provided statement context. Address conversion may create temporaries for nonvariables or vector-subscripted designators and may return refs, boxes, classes, or boxprocs depending on expression properties.

## Dependencies
The header depends on statement context, lowering utilities, FIR builder, HLFIR tools, FIR dialect, MLIR locations, HLFIR elemental address ops, `AbstractConverter`, and `SymMap`.

## Integration Points
Expression lowering, call lowering, assignment lowering, and procedure designator lowering use these APIs when HLFIR is enabled. Vector-subscripted designator helpers are used in modifiable contexts such as assignment LHS or input I/O.

## Risks
The address semantics intentionally differ from older `createSomeExtendedAddress`; callers must know whether contiguity temporaries are desired. Vector-subscripted entities are only modifiable in specific Fortran contexts. Cleanup returned by HLFIR translation must be attached or temporaries may leak.

## Test/Build Signals
Tests should cover HLFIR conversion of values, boxes, addresses, mutable boxes, procedure designators, polymorphic/derived entities, noncontiguous arrays, vector subscript assignment, and cleanup emission.
