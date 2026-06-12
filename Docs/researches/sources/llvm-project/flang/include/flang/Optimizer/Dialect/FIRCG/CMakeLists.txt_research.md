# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/FIRCG/CMakeLists.txt

## Purpose

This CMake file generates FIR CodeGen dialect operation declarations and definitions from `CGOps.td`.

## Important APIs and Data Structures

It sets `LLVM_TARGET_DEFINITIONS` to `CGOps.td`, invokes `mlir_tablegen` for `CGOps.h.inc` and `CGOps.cpp.inc`, and registers `CGOpsIncGen` as a public TableGen target.

## Control Flow

CMake schedules TableGen to emit FIRCG operation headers and definitions. The public target is used by CodeGen libraries that include generated FIRCG op declarations.

## Dependencies

It depends on `CGOps.td`, MLIR TableGen CMake macros, and public TableGen target support.

## Integration Points

Generated includes are consumed by `FIRCG/CGOps.h` and FIRCG operation implementation compilation units.

## Risks

Missing target dependencies can cause generated include races in parallel builds. The target name must match downstream build dependencies.

## Test/Build Signals

Build signals include successful generation of `CGOps.h.inc` and `CGOps.cpp.inc` and compilation of CodeGen rewrite/lowering code using FIRCG ops.
