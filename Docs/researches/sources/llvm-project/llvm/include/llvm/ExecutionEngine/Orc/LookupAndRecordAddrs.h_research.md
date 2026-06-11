# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/LookupAndRecordAddrs.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/LookupAndRecordAddrs.h`
- Purpose: helper to resolve a fixed set of symbols once and write their addresses into supplied `ExecutorAddr` storage.
- Important symbols: async and blocking `lookupAndRecordAddrs` overloads, `LookupKind`, `JITDylibSearchOrder`, vector of `(SymbolStringPtr, ExecutorAddr*)`, and `SymbolLookupFlags`.
- Dependencies / integration: depends on `ExecutionSession`, ORC symbol lookup machinery, and optionally weak lookup semantics. Useful for caching runtime/platform support function addresses after startup.
- Risks / study notes: weak lookup mode silently writes zero for missing symbols, so callers must validate before use. Raw pointer outputs mean lifetime/ownership of destination storage is the caller’s problem.
