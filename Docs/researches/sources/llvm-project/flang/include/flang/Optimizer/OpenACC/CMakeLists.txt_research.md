# Research: sources/llvm-project/flang/include/flang/Optimizer/OpenACC/CMakeLists.txt

## Purpose
This CMake file defines TableGen generation for Flang-specific OpenACC pass declarations.

## Important APIs/data structures
The generated artifact is `Passes.h.inc`, produced from `Passes.td` with the TableGen pass group name `FIROpenACC`. The public target is `FIROpenACCPassesIncGen`.

## Control flow
CMake sets `LLVM_TARGET_DEFINITIONS` to `Passes.td`, invokes `mlir_tablegen` to emit pass declarations, then exposes a public TableGen target for downstream dependencies.

## Dependencies
It depends on MLIR TableGen CMake support and the local OpenACC `Passes.td` file.

## Integration points
`OpenACC/Passes.h` includes the generated `Passes.h.inc`. OpenACC pass implementation libraries and tools must depend on `FIROpenACCPassesIncGen` before compiling generated includes.

## Risks
Incorrect TableGen group name or missing public target dependencies cause generated declaration failures. Because this file is tiny, build ordering errors are the most likely failure mode.

## Test/build signals
A clean build of Flang OpenACC pass headers is the main signal. Pass registration tests also confirm the generated declarations are wired into tools.
