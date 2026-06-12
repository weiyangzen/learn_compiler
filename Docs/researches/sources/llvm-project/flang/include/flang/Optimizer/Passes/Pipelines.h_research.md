# Research: sources/llvm-project/flang/include/flang/Optimizer/Passes/Pipelines.h

## Purpose
`Pipelines.h` declares utilities that assemble Flang FIR, HLFIR, OpenMP, codegen, and MLIR-to-LLVM pass pipelines for compiler and test tools.

## Important APIs/data structures
Key helpers include `addNestedPassToOps`, `addPassConditionally`, `addNestedPassConditionally`, `addNestedPassToAllTopLevelOperations`, `addCanonicalizerPassWithoutRegionSimplification`, `addCfgConversionPass`, `addAVC`, `addMemoryAllocationOpt`, `addCodeGenRewritePass`, `addTargetRewritePass`, `addBoxedProcedurePass`, name/debug/codegen pass helpers, `getFIRToLLVMPassOptions`, `registerDefaultInlinerPass`, `registerFlangPipelinePasses`, and pipeline constructors. Important types are `EnableOpenMP` and `OpenMPFIRPassPipelineOpts`.

## Control flow
Pipeline construction functions receive an `mlir::PassManager` and append passes in compiler-defined order. Template helpers add passes conditionally or across operation types. The custom canonicalizer helper disables region simplification to avoid FIR-specific invalid or expensive block argument promotion.

## Dependencies
The header depends on Flang codegen, HLFIR, OpenMP, transforms, command-line options, cross-tool helpers, MLIR conversion/transforms/pass infrastructure, LLVM debug options, and LLVM optimization levels.

## Integration points
This is the central bridge between command-line/tool configuration and concrete pass pipelines. It connects HLFIR lowering, OpenMP preprocessing, FIR optimization, FIR-to-LLVM conversion, debug info, and LLVM IR emission.

## Risks
Pass order is semantically important. Moving OpenMP FIR passes away from the immediate post-lowering position can make FIR incorrect with respect to OpenMP operations. Enabling region simplification in the wrong place can introduce unsupported FIR block arguments.

## Test/build signals
Build coverage confirms pass declarations and config types are visible. Pipeline tests should check default FIR optimization, HLFIR-to-FIR, OpenMP FIR preprocessing, codegen, and MLIR-to-LLVM pipelines under different optimization/debug/OpenMP settings.
