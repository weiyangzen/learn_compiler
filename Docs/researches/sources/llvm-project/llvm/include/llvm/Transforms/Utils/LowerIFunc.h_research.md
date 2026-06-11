# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/LowerIFunc.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/LowerIFunc.h`
Purpose: module pass declaration to replace calls to ELF ifuncs with indirect calls, for environments whose loaders do not support ifunc natively. Important symbol: `LowerIFuncPass::run(Module&, ModuleAnalysisManager&)`. Integration role: ABI compatibility lowering around `GlobalIFunc` users. Risk/study note: the header explicitly says constant initializer uses are not handled, so the pass is not a complete ifunc erasure in all IR situations.
