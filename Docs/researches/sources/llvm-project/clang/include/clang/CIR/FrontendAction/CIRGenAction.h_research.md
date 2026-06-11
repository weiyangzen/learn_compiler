# Research: sources/llvm-project/clang/include/clang/CIR/FrontendAction/CIRGenAction.h

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CIR/FrontendAction/CIRGenAction.h`
Purpose: frontend actions that drive CIR-based compilation outputs. Important symbols: `cir::CIRGenAction`, `OutputType` enum (`EmitAssembly`, `EmitCIR`, `EmitLLVM`, `EmitBC`, `EmitObj`), held `MLIRMod`/`MLIRCtx`, and derived action classes for each output mode. Dependencies: Clang `ASTFrontendAction`, MLIR module/context ownership types. Integration role: CIR-side analog of Clang’s LLVM `CodeGenAction`, bridging frontend execution to MLIR/CIR generation. Risks/study notes: `MLIRCtx` ownership is external/non-owning here; `CIRGenConsumer` is a friend and likely mutates stored module state directly.
