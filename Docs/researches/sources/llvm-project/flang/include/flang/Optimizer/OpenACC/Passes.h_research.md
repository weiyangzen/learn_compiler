# Research: sources/llvm-project/flang/include/flang/Optimizer/OpenACC/Passes.h

## Purpose
`OpenACC/Passes.h` declares Flang/FIR-specific OpenACC pass entry points and generated pass registration APIs.

## Important APIs/data structures
The generated pass surface is included through `flang/Optimizer/OpenACC/Passes.h.inc` under `GEN_PASS_DECL` and `GEN_PASS_REGISTRATION`. Explicit constructors include `createACCInitializeFIRAnalysesPass`, `createACCOptimizeFirstprivateMapPass`, `createACCRecipeBufferizationPass`, and `createACCUseDeviceCanonicalizerPass`.

## Control flow
The header itself only exposes declarations. Pass pipelines include it, call generated or explicit constructors, and register passes with MLIR's pass registry.

## Dependencies
It depends on FIR dialect, HLFIR dialect, MLIR OpenACC dialect, builtin ops, and MLIR pass infrastructure.

## Integration points
These passes are used in OpenACC lowering and optimization pipelines. The inclusion of FIR and HLFIR dialect headers signals that OpenACC transformations may inspect or generate FIR/HLFIR-specific IR.

## Risks
Pass declarations must match `Passes.td` and implementations. Missing dependent dialect declarations or stale generated includes can break pass construction or registration.

## Test/build signals
Build signals are generated include availability and successful compilation of OpenACC pass libraries. Runtime signals include pass registration and command-line pipeline parsing for the OpenACC pass names.
