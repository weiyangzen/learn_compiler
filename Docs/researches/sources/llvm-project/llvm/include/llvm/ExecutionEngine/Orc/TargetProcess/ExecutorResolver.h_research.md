# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TargetProcess/ExecutorResolver.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TargetProcess/ExecutorResolver.h`
Purpose: declares async symbol-resolution interfaces used inside the executor process, including a dylib-backed resolver. Important symbols/config: `ExecutorResolver`, `ResolveResult`, `YieldResolveResultFn`, and `DylibSymbolResolver`. Dependencies/integration: consumes `RemoteSymbolLookupSet` and returns `ExecutorSymbolDef` option vectors compatible with remote EPC lookup protocols. Risks/study notes: only the interface is visible, so important study points are how `tpctypes::DylibHandle` maps to concrete lookup scope and what thread/dispatcher context invokes `OnResolve`.
