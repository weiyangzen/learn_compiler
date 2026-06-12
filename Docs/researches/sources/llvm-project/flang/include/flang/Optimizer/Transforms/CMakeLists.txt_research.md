# Research: sources/llvm-project/flang/include/flang/Optimizer/Transforms/CMakeLists.txt

## Purpose
This CMake file defines TableGen generation for optimizer transform pass declarations.

## Important APIs/data structures
The generated artifact is `Passes.h.inc`, produced from `Passes.td` with pass group name `OptTransform`. The public TableGen target is `FIROptTransformsPassIncGen`.

## Control flow
CMake sets `LLVM_TARGET_DEFINITIONS`, runs `mlir_tablegen`, and registers the public generation target.

## Dependencies
It depends on MLIR TableGen CMake support and the local transform `Passes.td`.

## Integration points
`Transforms/Passes.h` includes the generated pass declarations. Transform implementation libraries and pass pipelines depend on this generated include.

## Risks
Missing target dependencies or mismatched generated names cause compile failures in pass headers or implementations.

## Test/build signals
A clean build of FIR transform pass headers and libraries is the main signal. Pass registry tests confirm the generated declarations are usable.
