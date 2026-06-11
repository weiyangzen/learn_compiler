# Research: sources/llvm-project/llvm/lib/Analysis/CodeMetrics.cpp

Source group: `group-006250-953ecb832da1`
Grouped report: `Docs/researches/groups/group-006250-953ecb832da1_research.md`

## `sources/llvm-project/llvm/lib/Analysis/CodeMetrics.cpp`
- Purpose: computes structural/code-size metrics for blocks/functions/loops, including instruction counts, call counts, vector usage, convergence properties, and non-duplicatability.
- Important symbols/config:
  - Ephemeral-value discovery helpers:
    - `appendSpeculatableOperands`
    - `completeEphemeralValues`
    - `CodeMetrics::collectEphemeralValues` for loop/function scopes
  - `extendsConvergenceOutsideLoop`
  - `CodeMetrics::analyzeBasicBlock`
  - Metrics updated include `NumInsts`, `NumCalls`, `NumInlineCandidates`, `NumVectorInsts`, `NumRets`, `NumBBInsts`, `usesDynamicAlloca`, `isRecursive`, `notDuplicatable`, `Convergence`.
- Dependencies: `AssumptionCache`, `LoopInfo`, `TargetTransformInfo`, convergence-control IR, instruction cost model.
- Integration role: reusable cost/shape summary for inlining and other profitability heuristics.
- Risks:
  - Ephemeral-value pruning depends on `llvm.assume` chains and only speculates through side-effect-free non-terminators.
  - Instruction counts are target-dependent via `TTI.getInstructionCost`.
  - `notDuplicatable` is conservative around tokens, convergent calls, indirect branches, and `cannotDuplicate` calls.
- Study notes: analyze in two phases: first identify ephemeral values to ignore, then walk instructions and accumulate metrics with special cases for calls, allocas, vectors, tokens, and convergence.
