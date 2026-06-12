# Research: sources/llvm-project/flang/include/flang/Optimizer/OpenACC/Passes.td

## Purpose
`OpenACC/Passes.td` defines FIR-specific OpenACC passes for initializing analyses, bufferizing OpenACC recipes, canonicalizing `use_device`, converting declare actions, and optimizing firstprivate mappings.

## Important APIs/data structures
Pass definitions are `ACCInitializeFIRAnalyses`, `ACCRecipeBufferization`, `ACCUseDeviceCanonicalizer`, `ACCDeclareActionConversion`, and `ACCOptimizeFirstprivateMap`. They define pass names such as `acc-initialize-fir-analyses`, `fir-acc-recipe-bufferization`, `acc-use-device-canonicalizer`, `acc-declare-action-conversion`, and `acc-optimize-firstprivate-map`.

## Control flow
The analysis initialization pass prepares OpenACC support and FIR alias analyses for following passes. Recipe bufferization rewrites recipe regions and data operations from `fir.box<T>` values to references to boxes. `use_device` canonicalization extracts host base addresses and rebuilds descriptors around device addresses. Declare-action conversion inserts recipe calls around allocation/deallocation actions. Firstprivate optimization hoists mapped-variable loads before compute regions.

## Dependencies
The file includes MLIR pass TableGen support. Pass records list dependent dialects such as FIR, HLFIR, and MLIR OpenACC.

## Integration points
Generated declarations are included by `OpenACC/Passes.h`. These passes connect FIR lowering to the generic MLIR OpenACC dialect and runtime-oriented transformations.

## Risks
Recipe bufferization changes region argument/result types and must update all users consistently. The analysis initialization pass must run early enough for dependent OpenACC passes. `use_device` rewriting is descriptor-sensitive and can break host/device pointer semantics if type cases are missed.

## Test/build signals
TableGen generation should succeed. IR tests should cover recipe bufferization for private/firstprivate/reduction, use-device box handling, declare allocation/deallocation actions, and firstprivate load hoisting.
