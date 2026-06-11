# Research: sources/llvm-project/llvm/include/llvm/CodeGen/ShadowStackGCLowering.h

Source group: `group-006180-d8188db5afd5`
Grouped report: `Docs/researches/groups/group-006180-d8188db5afd5_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/ShadowStackGCLowering.h`
- Purpose: declares the new-pass-manager module pass that lowers ShadowStack GC support.
- Important symbol: `ShadowStackGCLoweringPass::run(Module &, ModuleAnalysisManager &)`.
- Dependencies: only `llvm/IR/PassManager.h` is visible here; implementation details are intentionally hidden.
- Integration role: this is a required module-level transformation pass, likely inserted in GC-related codegen preparation before lower backend stages consume the rewritten IR.
- Risks/study note: header gives no policy/details; any behavior analysis requires the `.cpp`.
