# Research: sources/llvm-project/flang/include/flang/Optimizer/HLFIR/HLFIROpBase.td

## Purpose
`HLFIROpBase.td` defines the base HLFIR dialect metadata, the core `hlfir.expr` type, and TableGen type constraints used by HLFIR operation definitions.

## Important APIs/data structures
The main TableGen definitions are `hlfir_Dialect`, `hlfir_ExprType`, many `CPred`-based constraints such as `AnyFortranVariable`, `AnyFortranValue`, `AnyFortranEntity`, character expression constraints, array object constraints, mask constraints, polymorphic object constraints, and `hlfir_CharExtremumPredicateAttr`. `hlfir_ExprType` carries a shape, element type, and polymorphic flag, with generated helpers such as `isScalar`, `isArray`, `getRank`, `getElementExprType`, and `getUnknownExtent`.

## Control flow
This file is declarative. MLIR TableGen consumes the dialect/type/constraint definitions and emits C++ declarations and definitions. The predicates delegate runtime type checks to C++ helpers in the `hlfir` namespace.

## Dependencies
It includes MLIR attribute/type/op bases and FIR type TableGen definitions. Its constraints depend on functions declared in `HLFIRDialect.h`, and generated artifacts are wired by the HLFIR CMake file.

## Integration points
`HLFIROps.td` imports this file and uses its dialect, operation base constraints, and expression type. C++ code includes generated type and enum headers emitted from this file.

## Risks
The TableGen predicates are only as correct as their C++ implementations. Any change to `hlfir.expr` parameters affects assembly syntax, verifier behavior, operation constraints, and lowering passes.

## Test/build signals
Signals include successful generation of HLFIR type/attribute/enum `.inc` files and MLIR parser/printer tests for `hlfir.expr`. Operation verifier tests should cover the constraints declared here.
