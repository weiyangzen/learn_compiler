# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/DefineExternalSectionStartAndEndSymbols.h

Source group: `group-006331-acd7bed7c8be`
Grouped report: `Docs/researches/groups/group-006331-acd7bed7c8be_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/DefineExternalSectionStartAndEndSymbols.h`
Template utility pass that rewrites recognized external start/end section symbols into defined symbols at section bounds. Core pieces are `SectionRangeSymbolDesc`, `DefineExternalSectionStartAndEndSymbols`, and helper recognizers `identifyELFSectionStartAndEndSymbols` / `identifyMachOSectionStartAndEndSymbols`. Integration role: post-allocation convenience pass for object formats that expose linker-defined section boundary symbols. Risks/study notes: empty sections become absolute zero-valued symbols, section lookup is name-based, and the pass mutates the external symbol set so it must run after final block addresses are known.
