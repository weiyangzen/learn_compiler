# Research: sources/llvm-project/clang/unittests/Analysis/FlowSensitive/TestingSupport.h

Source group: `group-006112-fc3ffcf1a279`
Grouped report: `Docs/researches/groups/group-006112-fc3ffcf1a279_research.md`

## `sources/llvm-project/clang/unittests/Analysis/FlowSensitive/TestingSupport.h`
- Purpose: central header for flow-sensitive unit-test scaffolding.
- Important symbols/configuration: `AnalysisOutputs`, `AnalysisInputs<AnalysisT>` fluent builder, three `checkDataflow` overloads, `checkDataflowWithNoopAnalysis`, annotation/environment helpers, `ConstraintContext`, `parseFormulas`, and `MaxBlockVisitsInAnalysis = 2000`.
- Dependencies/integration: wraps AST construction, CFG creation, `DataflowAnalysisContext`, `Environment`, solver factory injection, and optional diagnostic callbacks; also defines `operator<<` for `DataflowAnalysisState<Lattice>` to improve test diagnostics.
- Risks/study notes: this file is the main integration surface for the whole test subtree. The annotation-based overload stores forked environments after annotated statements, so tests inspect post-statement state rather than arbitrary CFG internals.
