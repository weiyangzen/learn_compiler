# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/DebugInfoSupport.cpp

Source group: `group-006334-c5c339a9c33f`
Grouped report: `Docs/researches/groups/group-006334-c5c339a9c33f_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/DebugInfoSupport.cpp`
- Purpose: Preserves ELF DWARF sections through JITLink pruning and reconstructs a `DWARFContext` from a `LinkGraph`.
- Important symbols/configuration: `DWARFSectionNames` is generated from `Dwarf.def`; `preserveDebugSections` marks one live symbol per debug block or creates anonymous live symbols to keep blocks; `createDWARFContext` linearizes section contents into buffers, strips the leading `.` from section names, and builds `DWARFContext::create(...)`.
- Dependencies: `jitlink::LinkGraph`, `SectionRange`, `DWARFContext`, `SmallVectorMemoryBuffer`, and ELF-format assumptions.
- Integration role: Shared helper for profiling/debugging plugins that need source/line info after JITLink has transformed sections.
- Risks: Explicitly ELF-only; `getSectionData` assumes a simple object-style concatenation of section blocks and notes TODOs around alignment/offset handling, so fidelity may be imperfect for more complex layouts.
- Study notes: This file is the canonical source for “how ORC rehydrates DWARF from a linked graph,” and it is reused by both perf and VTune plugins.
