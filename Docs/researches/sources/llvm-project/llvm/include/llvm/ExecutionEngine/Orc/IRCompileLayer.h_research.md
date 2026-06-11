# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/IRCompileLayer.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/IRCompileLayer.h`
- Purpose: eager IR-to-object compilation layer sitting above an `ObjectLayer`.
- Important symbols: nested abstract `IRCompiler` with stored `IRSymbolMapper::ManglingOptions`, optional `NotifyCompiledFunction`, constructor taking `ExecutionSession`, base object layer, and compiler, plus `emit`.
- Dependencies / integration: extends `IRLayer`, forwards compiled object buffers into an `ObjectLayer`, and is used directly by `LLJIT`. Mangling options are carried by the compiler because symbol scanning/linkage decisions must match codegen configuration.
- Risks / study notes: thread-safety is partially signaled by `IRLayerMutex`; `NotifyCompiled` gives a post-compile hook that can affect layering assumptions. Compilation returns `MemoryBuffer`, so object format ownership/errors are deferred to the lower layer.
