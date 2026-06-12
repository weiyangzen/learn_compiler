# Research: sources/llvm-project/flang/lib/Optimizer/Dialect/CMakeLists.txt

## Purpose
This CMake file defines the main `FIRDialect` library and includes subdirectories for related optimizer dialect components. It is the build aggregation point for FIR dialect sources, CUF, FIRCG, MIF, and support code.

## Important APIs/Data Structures
The key build API is `add_flang_library(FIRDialect ...)`. The library includes sources for CUDA kernel interfaces, FIR attributes, dialect initialization, operation move interface, FIR operations/types, alias tags, Fortran variable interfaces, inlining, and safe temporary array copy attributes.

## Control Flow
Build processing first adds `Support`, `CUF`, `FIRCG`, and `MIF` subdirectories, then declares `FIRDialect` with sources, generated dependencies, link libraries, LLVM components, MLIR dependencies, and MLIR libraries.

## Dependencies
Generated dependencies include canonicalization patterns, CUDA kernel op interfaces, operation move interfaces, FIR ops, safe temp array copy interfaces, CUF attributes, and intrinsic generation. Link dependencies include `CUFAttrs` and `FIRDialectSupport`; MLIR dependencies include arith, OpenACC, OpenMP-to-LLVM, LLVM translation, and target LLVM export libraries.

## Integration Points
This file connects TableGen outputs and hand-written FIR dialect implementation into one library consumed by optimizer passes and codegen. It also ensures CUF attributes are available to FIR users.

## Risks
Missing generated dependencies can cause parallel build races. Link ordering matters because FIR depends on CUF attributes and FIR support. Adding new FIR dialect source files or generated interfaces requires updating this library definition.

## Test/Build Signals
The main signal is successful configuration and build of `FIRDialect`. Failures appear as missing generated headers, unresolved symbols from dialect/interface code, or missing MLIR/LLVM link libraries.
