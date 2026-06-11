# Research: sources/llvm-project/llvm/lib/Analysis/StackSafetyAnalysis.cpp

Source group: `group-006260-6bfb08bc07c6`
Grouped report: `Docs/researches/groups/group-006260-6bfb08bc07c6_research.md`

## `sources/llvm-project/llvm/lib/Analysis/StackSafetyAnalysis.cpp`
- Purpose: performs local and interprocedural stack access safety analysis for allocas and pointer parameters.
- Important symbols: `UseInfo`, `FunctionInfo`, `StackSafetyLocalAnalysis`, `analyzeAllUses`, `isSafeAccess`, `getStaticAllocaSizeRange`, `StackSafetyDataFlowAnalysis`, `createGlobalStackSafetyInfo`, `generateParamAccessSummary`, new/legacy pass wrappers.
- Dependencies/configuration: relies on `ScalarEvolution`, `ConstantRange`, `StackLifetime`, module summary/index types, ThinLTO summaries, and several hidden CLI flags/stats such as `stack-safety-max-iterations`, `stack-safety-run`, `stack-safety-print`.
- Integration role: locally summarizes access ranges and escapes, then propagates parameter effects through direct-call graphs and summary indexes to identify safe allocas and emit parameter-access summaries for ThinLTO.
- Risks: many conservative bailouts: unknown address spaces, non-SCEVable values, scalable sizes, indirect calls, interposable/declaration callees, unsafe/wrapped ranges, or expired lifetimes all degrade to unknown/full-set. Dataflow iteration caps out by forcing full-set after too many updates.
- Study notes: separate “safe memory range” reasoning from “unsafe access site” tracking. `UnsafeAccesses` is instruction-granular, while `Range` is a summary. The ThinLTO path rewrites summary calls to prevailing DSOLocal functions only.
