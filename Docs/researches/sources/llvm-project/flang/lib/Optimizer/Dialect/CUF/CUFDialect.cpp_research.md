# Research: sources/llvm-project/flang/lib/Optimizer/Dialect/CUF/CUFDialect.cpp

## Purpose
This file initializes the CUDA Fortran dialect by registering CUF attributes and generated CUF operations.

## Important APIs/Data Structures
The central API is `cuf::CUFDialect::initialize`. It calls `registerAttributes` and `addOperations` with the generated operation list from `CUFOps.cpp.inc`.

## Control Flow
Initialization runs when MLIR loads or constructs the CUF dialect. It registers attributes first, then expands the generated operation list into the dialect.

## Dependencies
The file depends on `CUFDialect.h`, `CUFOps.h`, `FIRDialect.h`, and the generated dialect implementation include `CUFDialect.cpp.inc`.

## Integration Points
All CUF operation parsing, verification, and construction require this dialect initialization. It also connects the attribute registration implemented in `CUFAttr.cpp` to the dialect lifecycle.

## Risks
If generated operation definitions are not synchronized with `CUFOps.h` or the CMake generated targets, dialect initialization fails at build time. Attribute registration order is simple but important for attributes used by generated operations.

## Test/Build Signals
Build signals include successful inclusion of `CUFDialect.cpp.inc` and `CUFOps.cpp.inc`. Runtime tests should load the CUF dialect, parse CUF operations, and confirm registered attributes are recognized.
