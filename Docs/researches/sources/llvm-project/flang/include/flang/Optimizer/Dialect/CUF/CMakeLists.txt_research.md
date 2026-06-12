# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/CUF/CMakeLists.txt

## Purpose

This CMake file generates CUF dialect and operation declarations/definitions and includes CUF attribute generation.

## Important APIs and Data Structures

It calls `add_subdirectory(Attributes)`, generates `CUFDialect.h.inc` and `.cpp.inc` from `CUFDialect.td`, generates `CUFOps.h.inc` and `.cpp.inc` from `CUFOps.td`, and registers `CUFOpsIncGen`.

## Control Flow

CMake processes attributes first, then dialect files, then operation files. Generated headers and definitions become dependencies for CUF dialect implementation and users.

## Dependencies

The file depends on `CUFDialect.td`, `CUFOps.td`, the `Attributes` child directory, and MLIR TableGen CMake macros.

## Integration Points

Generated includes are consumed by `CUFDialect.h`, `CUFOps.h`, and corresponding implementation files. CUF libraries should depend on `CUFOpsIncGen` and CUF attribute generation targets.

## Risks

Missing generation dependencies can cause parallel-build failures. If operation definitions reference generated attributes before the attribute target exists, builds can fail or become order-dependent.

## Test/Build Signals

Build signals include successful TableGen generation of dialect and op includes and compilation of CUF dialect libraries. Test signals are indirect through CUF parser/printer and verifier tests.
