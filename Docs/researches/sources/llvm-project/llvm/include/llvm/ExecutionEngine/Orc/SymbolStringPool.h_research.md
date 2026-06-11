# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/SymbolStringPool.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/SymbolStringPool.h`
Purpose: implements ORC’s thread-safe intern pool for symbol names plus owning and non-owning pooled-pointer types. Important symbols/config: `SymbolStringPool`, `SymbolStringPtr`, `NonOwningSymbolStringPtr`, `SymbolStringPoolEntryUnsafe`, refcounting via `std::atomic<size_t>`, and custom DenseMap sentinels are central. Dependencies/integration: nearly every ORC symbol API uses `SymbolStringPtr` identity semantics rather than raw strings. Risks/study notes: non-owning pointers become invalid once refcount drops to zero; low-bit sentinel encodings and manual retain/release APIs are powerful but easy to misuse across C or concurrent code.
