# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/CUF/CUFOps.h

## Purpose

`CUFOps.h` exposes generated C++ declarations for CUDA Fortran dialect operations.

## Important APIs and Data Structures

The header includes CUDA kernel and FIR operation move interfaces, CUF attributes and dialect, FIR types, MLIR LLVM dialect declarations, and MLIR op definition support. It then includes generated `CUFOps.h.inc`.

## Control Flow

There is no local control flow. Clients include this header to use generated operation classes such as allocation, data transfer, kernel launch, and stream-related CUF ops.

## Dependencies

Dependencies include FIR interfaces/types, CUF attributes/dialect, MLIR operation definitions, and generated operation declarations from `CUFOps.td`.

## Integration Points

CUF lowering, transformations, verifiers, and LLVM translation code use this header to manipulate CUDA Fortran operations. It links CUF operations to FIR types and marker interfaces.

## Risks

Generated includes must match TableGen definitions. Because CUF ops depend on FIR and CUDA kernel interfaces, target dependencies must be correct to avoid include-generation races.

## Test/Build Signals

Build signals include `CUFOps.h.inc` generation and successful compilation of CUF dialect implementation. Test signals include parse/print, verifier, and lowering tests for all CUF op classes.
