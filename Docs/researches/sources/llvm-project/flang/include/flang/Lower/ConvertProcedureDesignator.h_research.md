# Research: sources/llvm-project/flang/include/flang/Lower/ConvertProcedureDesignator.h

## Purpose
This header declares lowering for `evaluate::ProcedureDesignator` values to FIR and HLFIR forms, including procedure pointer initialization and passed-object procedure pointer component dereferencing.

## Important APIs/Data Structures
`convertProcedureDesignator()` returns a `fir::ExtendedValue` that may be a character box carrying function result length. `convertProcedureDesignatorToHLFIR()` returns a `hlfir::EntityWithAttributes` such as `!fir.boxproc<...>` or a tuple of boxproc and length. `convertProcedureDesignatorInitialTarget()` and `derefPassProcPointerComponent()` handle initialization and type-bound/procedure pointer component access.

## Control Flow
Lowering inspects the procedure designator to choose direct symbol, intrinsic, procedure pointer, dummy procedure, or component access behavior. For calls with a `PASS` actual argument, `derefPassProcPointerComponent()` uses the passed object to address and dereference the procedure pointer component being called.

## Dependencies
The header forward-declares MLIR location/value/type, FIR extended values, HLFIR entities, evaluate procedure designators, semantic symbols, `AbstractConverter`, `SymMap`, and `StatementContext`.

## Integration Points
Call interface construction, call lowering, dummy procedure argument passing, and procedure pointer initialization use these helpers. HLFIR expression conversion also uses the HLFIR procedure designator path.

## Risks
Character function designators may require length propagation. Procedure pointer components and type-bound procedures depend on correct passed-object handling. Initialization targets must match symbol attributes and FIR boxproc type expectations.

## Test/Build Signals
Tests should cover external procedures, dummy procedures, procedure pointers, character functions, type-bound procedure pointer components, initial procedure pointer targets, and HLFIR boxproc tuple lowering.
