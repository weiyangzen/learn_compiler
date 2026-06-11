# Research: sources/llvm-project/clang/lib/Analysis/CalledOnceCheck.cpp

Source group: `group-004845-9ffad46dea06`
Grouped report: `Docs/researches/groups/group-004845-9ffad46dea06_research.md`

## `sources/llvm-project/clang/lib/Analysis/CalledOnceCheck.cpp`
- Purpose: intra-procedural CFG-based analysis that enforces “called once” contracts on callback-like parameters and captured parameters, reporting never-called and double-call violations through `CalledOnceCheckHandler`.
- Important symbols: `ParameterStatus` encodes lattice-like states (`NoReturn`, `Escaped`, `DefinitelyCalled`, `NotCalled`, `MaybeCalled`, `Reported`, `NotVisited`); `State` stores per-tracked-parameter status per CFG block; `DeclRefFinder`, `NamesCollector`, and `NotCalledClarifier` are AST/diagnostic helpers; `CalledOnceChecker` runs the backward dataflow.
- Configuration and heuristics: tracks explicitly annotated `CalledOnceAttr` params plus optional convention-based candidates (`completionHandler`, `reply`, selector suffixes, `swift_async`, known GCD APIs in `KNOWN_CALLED_ONCE_PARAMETERS`); `SuppressOnConventionalErrorPaths` exists but is currently disabled.
- Dependencies and integration: depends on `AnalysisDeclContext`, `CFG`, `BackwardDataflowWorklist`, AST parent maps/visitors, Objective-C AST nodes, builtin inspection, and handler callbacks such as `handleDoubleCall`, `handleNeverCalled`, and block-guarantee reporting.
- Risks: deliberately lenient escape modeling can suppress real issues; block-call-site inference is shallow; cleanup attributes disable some path-completeness conclusions; conventional-name heuristics are high-value but inherently noisy; backward merging relies on carefully chosen bitmask semantics.
- Study notes: the central design choice is backward propagation from `EXIT`, which improves diagnostics for missing-call paths; the most important reading path is `check()` -> `joinSuccessors()` -> statement visitors -> `checkEntry()`.
