# Research: sources/llvm-project/flang/lib/Optimizer/Passes/Pipelines.cpp

## Purpose

`Pipelines.cpp` defines the standard Flang MLIR pass pipelines for HLFIR-to-FIR lowering, FIR optimization, OpenMP FIR preprocessing, FIR codegen, and MLIR-to-LLVM lowering. It also registers passes used by the pipeline for MLIR pass-manager printing options.

## Important APIs and Data Structures

- Generic helpers include `addNestedPassToAllTopLevelOperations()`, `addPassToGPUModuleOperations()`, conditional pass wrappers, and `addCanonicalizerPassWithoutRegionSimplification()`.
- Pipeline builders include `createDefaultFIROptimizerPassPipeline()`, `createHLFIRToFIRPassPipeline()`, `createOpenMPFIRPassPipeline()`, `createDefaultFIRCodeGenPassPipeline()`, and `createMLIRToLLVMPassPipeline()`.
- Codegen helpers include `getEmissionKind()`, `getFIRToLLVMPassOptions()`, `addDebugInfoPass()`, `addFIRToLLVMPass()`, and `addBoxedProcedurePass()`.
- `registerDefaultInlinerPass()` and `registerFlangPipelinePasses()` expose registration hooks.

## Control Flow

The full MLIR-to-LLVM pipeline first lowers HLFIR to FIR, including workshare and SIMD-only OpenMP handling when enabled. It then runs FIR optimization passes such as AVC, character conversion, simplification, memory allocation, inlining, LICM, polymorphic conversion, assumed-rank conversion, repacking optimization, FIR simplification, CFG conversion, complex pow conversion, and runtime call attributes. Codegen then runs MIF conversion, boxed procedure rewrite, alias tags when enabled, abstract-result conversion, FIR box rematerialization, codegen rewrite, name conversion, debug info, target rewrite, function attributes, OpenMP nontemporal lowering, FIR-to-LLVM, and OpenMP stack-to-shared handling.

## Dependencies

The file depends on Flang pass headers for FIR, HLFIR, OpenMP, and OpenACC, MLIR conversion and LLVM transform pass headers, LLVM command-line support, and shared command-line option globals.

## Integration Points

This file is the central sequencing point for many requested OpenMP and transform files: `MapsForPrivatizedSymbols` runs before `MapInfoFinalization`, `LowerWorkshare` runs during HLFIR-to-FIR OpenMP lowering, and `AddAliasTags` plus `AbstractResult` run in codegen. It is consumed by Flang drivers and test tools.

## Risks

Pass ordering is critical. Moving map finalization before map creation would miss descriptor maps; running CSE after FIR box rematerialization would undo that pass; debug and name conversion options affect ABI-visible output. Conditional hidden options can remove required transformations, so tests must distinguish debug-only bypasses from production configurations.

## Test and Build Signals

Build signals include successful linkage of every pass constructor used here. Tests should validate pipeline construction across `O0`, optimizing modes, OpenMP full vs SIMD-only, target-device OpenMP, debug-info modes, alias-analysis modes, GPU module handling, and pass registration for `--mlir-print-ir-before/after`.
