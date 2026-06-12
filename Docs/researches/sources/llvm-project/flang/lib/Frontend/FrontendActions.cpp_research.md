# Research: sources/llvm-project/flang/lib/Frontend/FrontendActions.cpp

## Purpose
This implementation provides Flang's concrete frontend actions: preprocessing output, syntax-only and debug dumps, source-location queries, FIR/HLFIR emission, LLVM IR/bitcode emission, assembly/object generation, plugin parse-tree action support, MLIR save-temps, optimization pipelines, backend diagnostics, offload embedding, and builtin bitcode linking.

## Important APIs/Data Structures
Action classes implement `beginSourceFileAction()` or `executeAction()`, especially `PrescanAction`, `PrescanAndParseAction`, `PrescanAndSemaAction`, debug actions, and `CodeGenAction`. `CodeGenAction` owns `mlirCtx`, `mlirModule`, `llvmCtx`, `llvmModule`, and a `BackendActionTy`. Important helpers include `saveMLIRTempFile()`, `addDependentLibs()`, `lowerHLFIRToFIR()`, `generateLLVMIR()`, `runOptimizationPipeline()`, `embedOffloadObjects()`, `linkBuiltinBCLibs()`, `getOutputStream()`, and `generateMachineCodeOrAssemblyImpl()`. `BackendRemarkConsumer` adapts LLVM backend diagnostics and optimization remarks to Clang diagnostics.

## Control Flow
Simple actions run the common prescan/parse/sema setup from `FrontendAction.cpp`, then print or query parser/semantic state. `CodeGenAction::beginSourceFileAction()` initializes LLVM and MLIR contexts, directly parses LLVM IR or MLIR inputs when applicable, or prescans/parses/semantically checks Fortran and lowers it through `LoweringBridge` into an MLIR module. It then applies immediate OpenMP FIR passes and the lowering verifier, saves initial FIR if requested, and returns with MLIR or LLVM state ready.

`CodeGenAction::executeAction()` creates or uses an output stream, handles direct FIR/HLFIR printing, generates LLVM IR when needed, sets target triple/data layout, links builtin bitcode libraries, embeds offload objects, installs a backend remark consumer, sets up optimization record output, runs the LLVM middle-end, and then either returns for IR/bitcode actions or invokes the target backend for assembly/object emission. Lowering to LLVM IR builds the MLIR-to-LLVM pipeline with target, math, OpenMP, vscale, reciprocal, vector-width, integer-wrap, and complex-range configuration before translating the MLIR module to LLVM IR.

## Dependencies
The file depends on Flang compiler instance/invocation/action/parser helpers, lowering bridge, lowering verifier, FIR/HLFIR/MLIR dialect support, FIR pass pipelines, target data layout utilities, semantics runtime type info, default kind mapping, and cross-tool offload helpers. It also uses MLIR parser/pass/translation APIs, Clang diagnostics/file manager, and broad LLVM IR, LTO, pass manager, target machine, profiling, remark, linker, offload object, and codegen support.

## Integration Points
`ExecuteCompilerInvocation.cpp` constructs these action classes based on `FrontendOptions::programAction`. `CompilerInvocation` drives all codegen and lowering configuration consumed here. `ParserActions.cpp` supplies parse-tree dumping, preprocessing formatting, and parse-tree lowering helpers. The output and timing streams come from `CompilerInstance`. LLVM and MLIR pass plugins loaded by the frontend tool are registered into the pass builder or invoked before codegen.

## Risks
Phase ordering is critical. OpenMP FIR cleanup passes must run immediately after lowering, and verifier failures must stop compilation. MLIR contexts, LLVM contexts, and modules are reset per input; stale module state would corrupt multi-input handling. `saveMLIRTempFile()` derives paths from output/input names and can fail compilation. Backend output streams must outlive legacy pass managers. Optimization records are set up before middle-end passes and must report file, pattern, and format errors. LLVM IR inputs have their triple/data layout overwritten to match the target machine, intentionally warning on mismatch. Offload and builtin bitcode linking failures are reported but require callers to avoid continuing with invalid modules.

## Test/Build Signals
Tests should exercise every frontend action, `-emit-fir`, `-emit-hlfir`, `-emit-llvm`, `-emit-llvm-bc`, `-S`, `-emit-obj`, MLIR/LLVM IR input paths, `-save-temps`, OpenMP and OpenMP SIMD lowering, vscale target behavior, LTO and fat LTO output, optimization remarks and records, pass plugins, offload embedding, builtin bitcode linking, target triple override warnings, and output stream paths. Build signals include MLIR/FIR pipeline registration, LLVM pass-manager API compatibility, target backend availability, and Clang diagnostic IDs.
