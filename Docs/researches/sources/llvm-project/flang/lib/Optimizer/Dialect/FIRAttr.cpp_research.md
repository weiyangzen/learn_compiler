# Research: sources/llvm-project/flang/lib/Optimizer/Dialect/FIRAttr.cpp

## Purpose
This file implements FIR dialect attributes, including custom storage, parsing, printing, and registration. It covers SELECT TYPE, SELECT CASE interval attributes, real literal attributes, and generated FIR attributes.

## Important APIs/Data Structures
Custom storage classes are `fir::detail::RealAttributeStorage` and `TypeAttributeStorage`. Public attribute APIs include `ExactTypeAttr`, `SubclassAttr`, interval attributes, `RealAttr`, `FortranVariableFlagsAttr::parse/print`, `parseFirAttribute`, `printFirAttribute`, and `FIROpsDialect::registerAttributes`.

## Control Flow
Generated attribute parsing is attempted first. If no generated attribute matches, the parser handles exact type, subclass, interval marker, and real attributes. Real attributes parse either decimal text or `i` hex bit patterns according to `KindMapping`. Printing mirrors these cases and falls back to generated printers.

## Dependencies
The file depends on FIR attribute/dialect headers, kind mapping, MLIR attribute storage, builders, builtin types, dialect implementation support, LLVM string utilities, and generated FIR enum/attribute implementation includes.

## Integration Points
FIR dialect initialization calls `registerAttributes`. FIR parser/printer methods in `FIRDialect.cpp` delegate attribute handling to this file. SELECT TYPE/CASE lowering, constant real representation, and variable metadata all depend on these attributes being stable.

## Risks
`RealAttributeStorage` equality uses APFloat comparison, so bit-distinct NaN-like payload handling should be considered carefully. Parser logic depends on textual forms and kind mapping semantics. Generated and custom attribute names must not collide.

## Test/Build Signals
Tests should parse and print exact type, subclass, interval attributes, real decimal and hex forms, and Fortran variable flag sets. Build signals include successful generation of `FIREnumAttr.cpp.inc` and `FIRAttr.cpp.inc`.
