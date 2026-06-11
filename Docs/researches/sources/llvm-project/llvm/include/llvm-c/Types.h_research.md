# Research: sources/llvm-project/llvm/include/llvm-c/Types.h

Source group: `group-006149-3ba83ecd20c5`
Grouped report: `Docs/researches/groups/group-006149-3ba83ecd20c5_research.md`

## `sources/llvm-project/llvm/include/llvm-c/Types.h`
- Purpose: central declaration point for LLVM C API opaque reference types and `LLVMBool`.
- Important symbols: opaque refs for memory buffers, contexts, modules, types, values, blocks, metadata, builders, pass managers, uses, attributes, diagnostics, comdats, JIT event listeners, binaries, debug records, and more.
- Dependencies/integration: depends only on `DataTypes.h` and `ExternC.h`; virtually every other `llvm-c` header in this subset depends on it.
- Risks/study notes: the comments explain the core design constraint: C callers see base opaque pointers even when functions semantically require specific subclasses. That means type correctness is largely contract-based and validated in implementation, not by the C type system.
