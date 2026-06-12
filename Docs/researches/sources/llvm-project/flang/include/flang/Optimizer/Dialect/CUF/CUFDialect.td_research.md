# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/CUF/CUFDialect.td

## Purpose

`CUFDialect.td` defines the base TableGen dialect metadata for CUDA Fortran (`cuf`) operations and attributes.

## Important APIs and Data Structures

It defines `CUFDialect : Dialect` with name `cuf`, summary and description, default attribute printer/parser enabled, C++ namespace `::cuf`, dependent dialect `fir::FIROpsDialect`, and an extra private `registerAttributes` declaration.

## Control Flow

TableGen emits dialect declaration and definition code from this definition. At runtime, the dialect registers its operations and CUF attributes with an MLIR context.

## Dependencies

It includes MLIR attr/type base, enum attr, and op base definitions. It declares a dependency on the FIR dialect because CUF operations use FIR types and are tightly coupled with FIR/HLFIR.

## Integration Points

CUF attributes and ops include this dialect definition. CMake generates `CUFDialect.h.inc` and `.cpp.inc` from it.

## Risks

The dependency on FIR is structural; attempting to invert it would create layering problems. Attribute registration must stay in sync with generated CUF attributes.

## Test/Build Signals

Build signals include successful TableGen generation and dialect registration compilation. Test signals include textual IR parse/print for `cuf` operations and loading the dialect with FIR available.
