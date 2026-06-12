# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/CUF/CUFDialect.h

## Purpose

`CUFDialect.h` declares the generated C++ class for the CUDA Fortran MLIR dialect.

## Important APIs and Data Structures

The header includes MLIR dialect, symbol table, bytecode, call, function, loop-like, and side-effect interfaces, then includes generated `CUFDialect.h.inc`.

## Control Flow

There is no implementation flow. Including this header gives clients access to the generated CUF dialect class and registration surface.

## Dependencies

Dependencies are MLIR core dialect and interface headers plus the generated CUF dialect include.

## Integration Points

CUF operation and attribute headers include this file. Dialect registration code uses the generated class to make CUDA Fortran operations and attributes available in an MLIR context.

## Risks

Generated include availability is required. Interface includes must remain broad enough for generated operations and dialect declarations that mention MLIR interfaces.

## Test/Build Signals

Build signals include successful generation of `CUFDialect.h.inc` and compilation of CUF dialect users. Test signals include MLIR context registration and parsing of `cuf` dialect IR.
