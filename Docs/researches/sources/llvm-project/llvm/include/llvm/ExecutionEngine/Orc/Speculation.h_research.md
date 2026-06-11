# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Speculation.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Speculation.h`
Purpose: defines speculative compilation support for lazy JIT mode, including impl-symbol tracking, a `Speculator`, and an `IRSpeculationLayer`. Important symbols/config: `ImplSymbolMap`, `Speculator::launchCompile`, `addSpeculationRuntime`, `registerSymbols`, and `IRSpeculationLayer::emit` are the key pieces. Dependencies/integration: integrates with ORC lookup APIs, lazy stubs/aliases, `MangleAndInterner`, and optional analysis output from `SpeculateAnalyses`. Risks/study notes: comments acknowledge incomplete handling of precompiled symbols and callsite updates; concurrency is manually managed with mutexes around shared maps, and speculative compilation deliberately tolerates lookup failure by reporting errors asynchronously.
