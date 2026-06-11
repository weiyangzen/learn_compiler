# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/Symbolize/Symbolize.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/Symbolize/Symbolize.h`
Top-level LLVM symbolizer API and cache manager. Important content includes `LLVMSymbolizer::Options`, overloads for code/data/frame/symbol lookup by object/path/build-id, module/object creation helpers, debug-file discovery helpers, build-id fetcher support, and the LRU-managed `CachedBinary`. Dependencies span `DIContext`, object binaries, build-id fetching, maps/ilist containers, and `SymbolizableModule`. Integration-wise this is the orchestration layer between binaries, debug info, caching, and formatting clients. Risk/study note: cache pruning invalidates previously returned debug-info references, which is an important lifetime contract.
