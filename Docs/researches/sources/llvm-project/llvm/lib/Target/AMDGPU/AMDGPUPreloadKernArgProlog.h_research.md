# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPreloadKernArgProlog.h

Source group: `group-006439-1da394222029`
Grouped report: `Docs/researches/groups/group-006439-1da394222029_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPreloadKernArgProlog.h`
Purpose: declares the new-PM wrapper for the kernarg preload compatibility prologue pass.

Important symbols/configuration:
- `AMDGPUPreloadKernArgPrologPass::run(MachineFunction&, MachineFunctionAnalysisManager&)`.

Dependencies/integration:
- Machine pass manager only; implementation lives entirely in the cpp.

Risks:
- Minimal surface; preservation behavior is defined in the cpp via `getMachineFunctionPassPreservedAnalyses()` only on no-change.

Study notes:
- Header is intentionally tiny because all policy is target/subtarget driven in the implementation.
