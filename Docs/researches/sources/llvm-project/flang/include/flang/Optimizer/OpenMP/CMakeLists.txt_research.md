# Research: sources/llvm-project/flang/include/flang/Optimizer/OpenMP/CMakeLists.txt

## Purpose
This CMake file defines TableGen generation for Flang-specific OpenMP pass declarations.

## Important APIs/data structures
It generates `Passes.h.inc` from `Passes.td` with pass group name `FlangOpenMP`, and exposes the public TableGen target `FlangOpenMPPassesIncGen`.

## Control flow
CMake sets `LLVM_TARGET_DEFINITIONS`, invokes `mlir_tablegen`, and registers the generated include target for downstream compilation dependencies.

## Dependencies
It depends on MLIR TableGen CMake support and the local OpenMP `Passes.td`.

## Integration points
`OpenMP/Passes.h` includes the generated declarations. OpenMP pass implementation libraries and pipeline code must depend on this TableGen target.

## Risks
Build-order issues or a mismatched pass group name can make generated declarations unavailable. Because this file only wires generation, failures usually appear as missing include or missing generated symbol errors.

## Test/build signals
A clean build of OpenMP pass headers and pass libraries is the key signal. Tool pass-registration output confirms the generated pass declarations are used.
