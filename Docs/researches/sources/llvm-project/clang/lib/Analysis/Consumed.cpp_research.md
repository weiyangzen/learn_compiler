# Research: sources/llvm-project/clang/lib/Analysis/Consumed.cpp

Source group: `group-004845-9ffad46dea06`
Grouped report: `Docs/researches/groups/group-004845-9ffad46dea06_research.md`

## `sources/llvm-project/clang/lib/Analysis/Consumed.cpp`
- Purpose: intra-procedural typestate analysis for “consumable” objects, tracking states like `unconsumed`, `consumed`, and `unknown` across CFG paths and emitting diagnostics for misuse.
- Important symbols: numerous attribute mappers (`ConsumableAttr`, `CallableWhenAttr`, `ParamTypestateAttr`, `ReturnTypestateAttr`, `SetTypestateAttr`, `TestTypestateAttr`); `PropagationInfo` carries transient expression/test facts; `ConsumedStmtVisitor` propagates typestate through expressions and calls; `ConsumedStateMap` stores variable and temporary states; `ConsumedBlockInfo` manages per-block state joining and loop handling; `ConsumedAnalyzer::run()` drives the CFG traversal.
- Dependencies and integration: depends on `AnalysisDeclContext`, `CFG`, `PostOrderCFGView`, AST visitors, destructor CFG elements, and a `ConsumedWarningsHandlerBase` sink for all warnings.
- Behavioral details: method/function calls both validate preconditions and mutate caller-side states; boolean tests can split states across branches; loop backedges intersect states and warn on mismatches; temporaries are tracked separately from named vars.
- Risks: file comments list many deferred limitations, including incomplete loop/boolean precision and limited diagnostics; intersections often collapse to `CS_Unknown`, reducing precision; analysis is intra-procedural and annotation-driven.
- Study notes: the core mental model is typestate over CFG joins plus attribute semantics on APIs; the main execution path is `run()` -> `ConsumedStmtVisitor` per block -> `splitState()` for conditional refinement.
