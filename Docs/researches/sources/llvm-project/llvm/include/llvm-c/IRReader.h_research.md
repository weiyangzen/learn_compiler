# Research: sources/llvm-project/llvm/include/llvm-c/IRReader.h

Source group: `group-006149-3ba83ecd20c5`
Grouped report: `Docs/researches/groups/group-006149-3ba83ecd20c5_research.md`

## `sources/llvm-project/llvm/include/llvm-c/IRReader.h`
- Purpose: C entry points for parsing textual LLVM IR from memory buffers into `LLVMModuleRef`.
- Important symbols: `LLVMParseIRInContext` (deprecated, consumes buffer) and `LLVMParseIRInContext2` (non-consuming buffer ownership).
- Dependencies/integration: uses `LLVMContextRef`, `LLVMMemoryBufferRef`, `LLVMModuleRef`; sits at the front of pipelines that later feed linkers, passes, JITs, or codegen.
- Risks/study notes: the old/new functions differ materially in memory-buffer ownership. Parsing errors are returned as human-readable messages that must be disposed via `LLVMDisposeMessage`, not the error APIs from `Error.h`.
