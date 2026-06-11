# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils.h`
Purpose: umbrella legacy-pass utility factory header. Key symbols: factories and IDs for `LowerInvoke`, `LowerSwitch`, entry/exit instrumentation, `BreakCriticalEdges`, `LCSSA`, mem2reg/reg2mem, `LoopSimplify`, `UnifyLoopExits`, `FixIrreducible`, `CanonicalizeFreezeInLoops`, `LowerGlobalDtorsLegacy`, `StripConvergenceIntrinsics`. Dependencies: legacy `ModulePass`/`FunctionPass`/`Pass`. Integration: central legacy API for common utility transforms used by many pipelines. Risks/study notes: pass IDs here are part of old-PM integration contracts; comments document required-analysis relationships such as critical-edge breaking and loop simplify.
