# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/TableManager.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/TableManager.h`
- Purpose: CRTP helper for lazily built linker tables like GOT/PLT. Important symbol is template `TableManager<TableManagerImplT>`.
- Dependencies / integration: uses `DenseMap<SymbolStringPtr, Symbol*>` to memoize per-target entries and expects derived classes to provide `createEntry` and `getSectionName`. Risks and study notes: only named targets are supported, pre-existing entries must be registered manually, and the header contains a typo in comment text (`getEntyrForTarget`) but API spelling is correct.
