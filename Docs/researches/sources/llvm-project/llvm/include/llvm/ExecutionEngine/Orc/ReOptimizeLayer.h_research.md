# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/ReOptimizeLayer.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/ReOptimizeLayer.h`
Purpose: defines an `IRLayer` that can emit an initial IR version, inject profiling, and later reoptimize/redeploy newer versions. Important symbols/config: `AddProfilerFunc`, `ReOptimizeFunc`, `CallCountThreshold`, `reoptimizeIfCallFrequent`, and nested `ReOptMaterializationUnitState` track module identity, version, active `ResourceTracker`, and reoptimization state. Dependencies/integration: depends on `ThreadSafeModule`, `RedirectableSymbolManager`, ORC runtime dispatch registration, and `ResourceManager` hooks to swap old/new definitions safely. Risks/study notes: versioning and `OldRT` lifetime are central; comments warn old code must remain live until no invocation can reach it, and the per-MU mutex/state transitions (`tryStartReoptimize`, success/fail) are the key implementation surface to inspect next.
