# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/SelfExecutorProcessControl.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/SelfExecutorProcessControl.h`
Purpose: declares `ExecutorProcessControl` for the self-hosted/in-process case, where JIT’d code executes in the same process. Important symbols/config: static `Create`, `runAsMain`/`runAsVoidFunction`/`runAsIntFunction`, `callWrapperAsync`, and default factory methods for memory manager/dylib manager/memory access define the service surface. Dependencies/integration: it plugs into ORC EPC abstractions, wrapper-function dispatch, and optionally an Apple-only `UnwindInfoManager`. Risks/study notes: comments warn this is for in-process JITs; pointer/address conversions and wrapper calls are safe only under that assumption.
