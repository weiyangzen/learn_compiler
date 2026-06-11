# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/BacktraceTools.cpp

Source group: `group-006333-b422aeded87a`
Grouped report: `Docs/researches/groups/group-006333-b422aeded87a_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/BacktraceTools.cpp`
Provides tools for dumping JIT symbol tables and post-processing backtraces using those dumps. `SymbolTableDumpPlugin::modifyPassConfig` injects a post-allocation pass that writes graph/symbol addresses to a file; `DumpedSymbolTable` parses the dump and `symbolicate` appends best-match symbol names plus graph names to backtrace lines ending in hex addresses. Dependencies include Orc plugin interfaces, JITLink pass configuration, `MemoryBuffer`, formatting helpers, and filesystem streams. Risks/study notes: dump parsing is deliberately permissive and skips malformed rows, symbolication uses nearest-lower-address within a 2 GiB window, and anonymous / `NoAlloc` symbols are intentionally excluded.
