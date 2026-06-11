# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TargetProcess/SimpleExecutorDylibManager.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TargetProcess/SimpleExecutorDylibManager.h`
Purpose: executor-side bootstrap service for opening dylibs and resolving symbols within them. Important symbols/config: `open`, `shutdown`, `addBootstrapSymbols`, `openWrapper`, `resolveWrapper`, `DylibSet`, and `Resolvers`. Dependencies/integration: used by remote EPC clients through the symbol names/signatures declared in `OrcRTBridge.h`. Risks/study notes: lifetime is split between raw dylib handles and `ExecutorResolver` objects under a mutex; shutdown must cleanly release both.
