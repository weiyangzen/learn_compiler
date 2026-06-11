# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/SimpleExecutorDylibManager.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/SimpleExecutorDylibManager.cpp`
Purpose: executor-side bootstrap service for opening dylibs and resolving symbols through stored `ExecutorResolver` instances. Important methods are `open`, `shutdown`, bootstrap symbol registration, and wrappers `openWrapper` / `resolveWrapper`; `open` stores a `DylibSymbolResolver` per loaded handle and returns its address as the handle to use for resolution. Dependencies are `sys::DynamicLibrary`, shared bridge signatures, futures/promises, and `DylibSymbolResolver`. Risks/study notes: no true unload exists, `Mode` bits are rejected unless zero, and the resolve wrapper blocks on an async resolver via promise/future bridging.
