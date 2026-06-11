# Research: sources/llvm-project/clang/lib/CIR/FrontendAction/CIRGenAction.cpp

Source group: `group-004869-351d0234c790`
Grouped report: `Docs/researches/groups/group-004869-351d0234c790_research.md`

## `sources/llvm-project/clang/lib/CIR/FrontendAction/CIRGenAction.cpp`
- Purpose: frontend integration that drives AST-to-CIR generation, optional CIR pass pipeline execution, optional CIR/MLIR temp dumping, CIR verification, and final lowering to LLVM IR / backend output.
- Important symbols/configuration: `getBackendActionFromOutputType`, `lowerFromCIRToLLVMIR`, `CIRGenConsumer`, and `CIRGenAction` subclasses (`EmitCIRAction`, `EmitLLVMAction`, etc.); `HandleTranslationUnit` is the main flow point.
- Dependencies/integration: owns a `CIRGenerator`, uses `runCIRToCIRPasses`, optionally verifies with `Gen->verifyModule()`, lowers through `direct::lowerDirectlyFromCIRToLLVMIR`, then calls Clang `emitBackendOutput`; honors frontend flags like `ClangIRDisablePasses`, `ClangIRDisableCIRVerifier`, save-temps prefix, and output mode.
- Risks: verification failure is fatal before passes; pass pipeline failure reports diagnostics and stops; temp-file emission ignores write errors except simple checks; action-to-backend mapping asserts if misused with `EmitCIR`.
- Study notes: this is the top-level orchestration point connecting the frontend AST world to CIR passes and then to LLVM/backend emission.
