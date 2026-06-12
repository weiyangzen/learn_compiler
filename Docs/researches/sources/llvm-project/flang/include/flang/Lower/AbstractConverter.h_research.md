# Research: sources/llvm-project/flang/include/flang/Lower/AbstractConverter.h

## Purpose
This header defines the abstract lowering service interface used to convert evaluated Fortran frontend artifacts into FIR/MLIR. It is the central dependency boundary for expression, variable, type, and statement lowering helpers.

## Important APIs/Data Structures
`AbstractConverter` exposes symbol mapping, expression lowering (`genExprAddr`, `genExprValue`, `genExprBox`, `genExprMutableBox`), type generation, location creation, FIR builder/module/context access, name mangling, folding context, host association, dummy argument metadata, statement context access, runtime status/errmsg generation, evaluation lowering, MLIR symbol table, and MLIR state stack. Aliases include `SomeExpr`, `SymbolRef`, `TypeConstructionStack`, and `ExprToValueMap`.

## Control Flow
Concrete converters implement this interface. Lowering helpers call into it to look up or bind symbols, lower subexpressions, generate FIR types, create MLIR locations, and emit operations through `FirOpBuilder`. Expression override maps can temporarily replace selected expression lowering results.

## Dependencies
The header depends on lowering options, PFT definitions, statement context, support utilities, symbol map, FIR builder/box value/attributes, semantic symbols, MLIR builders/modules/operations, and LLVM containers.

## Integration Points
Most headers in `flang/Lower` take `AbstractConverter&`. `LoweringBridge` provides the concrete lowering context. Conversion helpers for expressions, variables, calls, constants, allocatables, and types use this interface to share state without depending on concrete bridge implementation.

## Risks
This is a broad virtual interface; changes are high blast-radius and require updates in concrete converter implementations. Many methods assume valid current builder insertion points, symbol-map scopes, and current function state. Incorrect expression overrides or symbol bindings can affect all subsequent lowering.

## Test/Build Signals
Build failures in concrete converter implementations immediately signal interface drift. Lowering tests should exercise symbol binding, expression address/value/box paths, host association, dummy argument metadata, type generation, coarray checks, and MLIR symbol table use.
