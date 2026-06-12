# Research: sources/llvm-project/flang/include/flang/Optimizer/Transforms/Passes.td

## Purpose
`Transforms/Passes.td` defines the main FIR optimizer transform pass catalog, including FIR/SCF/CFG conversion, affine promotion/demotion, array value copy, name conversion, memory optimization, debug info, alias tagging, algebraic simplification, polymorphic and assumed-rank lowering, CUDA Fortran transforms, runtime call attributes, FIR simplification, complex power conversion, array repacking optimization, MIF conversion, and FIR-specific LICM.

## Important APIs/data structures
Representative pass definitions include `AbstractResultOpt`, `AffineDialectPromotion`, `AffineDialectDemotion`, `FIRToSCFPass`, `AnnotateConstantOperands`, `ArrayValueCopy`, `CharacterConversion`, `CFGConversion`, `ExternalNameConversion`, `CompilerGeneratedNamesConversion`, `MemRefDataFlowOpt`, `FIRToMemRef`, `AddDebugInfo`, `SimplifyIntrinsics`, `MemoryAllocationOpt`, `ConstantArgumentGlobalisationOpt`, `StackArrays`, `StackReclaim`, `AddAliasTags`, `SimplifyRegionLite`, `AlgebraicSimplification`, `PolymorphicOpConversion`, `LoopVersioning`, `VScaleAttr`, `FunctionAttr`, `AssumedRankOpConversion`, the CUF pass family, `SetRuntimeCallAttributes`, `GenRuntimeCallsForTest`, `SimplifyFIROperations`, `ConvertComplexPow`, `OptimizeArrayRepacking`, `MIFOpConversion`, and `LoopInvariantCodeMotion`.

## Control flow
MLIR TableGen emits pass declarations, option structures, and registration functions. In actual pipelines these passes form a staged lowering path: high-level FIR abstractions are simplified, structured control flow is converted, memory and array representations are normalized, names/debug/attributes are prepared, CUDA/MIF/runtime operations are lowered, and LLVM-facing attributes are attached.

## Dependencies
The file includes MLIR pass TableGen support and records dependent dialects per pass, including FIR, func, affine, SCF, memref, LLVM, DLTI, GPU, NVVM, CUF, complex, arith, and control-flow dialects.

## Integration points
Generated declarations are included by `Transforms/Passes.h`. `Pipelines.h` sequences these passes for optimization and codegen. The pass names and options are command-line pipeline contracts.

## Risks
Many passes are required before codegen; disabling or reordering them can leave unsupported FIR operations. CUDA Fortran and data-layout-sensitive passes require correct target information. Name-conversion passes can affect ABI and symbol visibility.

## Test/build signals
Signals include TableGen generation, pass registration, and lit tests for each pass name and option. Integration pipelines should verify full FIR-to-LLVM lowering at O0 and optimized levels, with CUDA/OpenMP/debug/name-conversion variations.
