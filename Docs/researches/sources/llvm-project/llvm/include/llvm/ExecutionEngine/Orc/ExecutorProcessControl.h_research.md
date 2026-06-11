# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/ExecutorProcessControl.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/ExecutorProcessControl.h`
- Purpose: core abstraction for interacting with the executor process: target metadata, wrapper/RPC invocation, bootstrap state, default service creation, and entrypoint execution.
- Important symbols: `IncomingWFRHandler`, `RunInPlace`, `RunAsTask`, `JITDispatchInfo`, bootstrap map/symbol accessors, `createDefaultMemoryManager` / `createDefaultDylibMgr` / `createDefaultMemoryAccess`, `runAsMain` / `runAsVoidFunction` / `runAsIntFunction`, raw `callWrapperAsync`, SPS helpers, and `disconnect`.
- Dependencies / integration: central dependency for most remote ORC services. It owns a `SymbolStringPool`, `TaskDispatcher`, target triple/page size/bootstrap maps, and later gets attached to an `ExecutionSession`.
- Risks / study notes: dispatch policy is significant; `RunInPlace` can block listener threads, while `RunAsTask` uses the dispatcher. Bootstrap symbol/value deserialization is ABI-sensitive, and many higher-level generic managers assume these maps are populated correctly.
