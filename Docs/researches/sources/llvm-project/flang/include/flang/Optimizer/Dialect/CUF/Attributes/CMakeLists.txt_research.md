# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/CUF/Attributes/CMakeLists.txt

## Purpose

This CMake file generates CUF dialect attribute and enum attribute headers from `CUFAttr.td`.

## Important APIs and Data Structures

It sets `LLVM_TARGET_DEFINITIONS`, invokes `mlir_tablegen` for `CUFEnumAttr.h.inc`, `CUFEnumAttr.cpp.inc`, `CUFAttr.h.inc`, and `CUFAttr.cpp.inc`, and declares `CUFAttrsIncGen` as a public TableGen target.

## Control Flow

CMake schedules TableGen generation of enum and attribute declaration/definition includes. The public target gives CUF dialect libraries a dependency anchor.

## Dependencies

It depends on `CUFAttr.td`, MLIR TableGen CMake macros, and `add_public_tablegen_target`.

## Integration Points

Generated files are included by `CUFAttr.h` and CUF dialect implementation files. CUF ops use the generated attribute classes and enums.

## Risks

Missing or stale generated includes can break CUF builds. Target dependency omissions may appear only under parallel builds.

## Test/Build Signals

Build signals include generation of all four include files, availability of `CUFAttrsIncGen`, and successful compilation of CUF attribute and operation users.
