# Research: sources/llvm-project/llvm/include/llvm/CodeGen/LiveDebugValuesPass.h

Source group: `group-006173-d60274f726e3`
Grouped report: `Docs/researches/groups/group-006173-d60274f726e3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/LiveDebugValuesPass.h`
- Purpose: declares a machine-function pass wrapper for live debug values processing in the new PM.
- Important symbols: `LiveDebugValuesPass`, constructor flag `ShouldEmitDebugEntryValues`, `run`, and `printPipeline`.
- Dependencies: machine pass manager and `raw_ostream`.
- Integration role: pass-pipeline surface for preserving/propagating variable location info after register allocation and other MIR transformations.
- Risks/invariants: the constructor flag affects emitted debug-entry values, which can change debug-info fidelity/size. No other policy is visible here.
- Study notes: compare with `LiveDebugVariables.h`; this pass is the pipeline-facing hook, while `LiveDebugVariables` is the analysis/state container.
