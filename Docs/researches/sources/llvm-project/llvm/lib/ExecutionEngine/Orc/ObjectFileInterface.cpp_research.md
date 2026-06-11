# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/ObjectFileInterface.cpp

Source group: `group-006336-c53b5633a1e4`
Grouped report: `Docs/researches/groups/group-006336-c53b5633a1e4_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/ObjectFileInterface.cpp`
- Purpose: derive a `MaterializationUnit::Interface` from an object file by enumerating exported/defined symbols and detecting initializer sections.
- Important symbols/config: `getObjectFileInterface`, per-format helpers `getMachOObjectFileSymbolInfo`, `getELFObjectFileSymbolInfo`, `getCOFFObjectFileSymbolInfo`, `getXCOFFObjectFileSymbolInfo`, `getGenericObjectFileSymbolInfo`, plus `addInitSymbol`.
- Dependencies: LLVM object-file readers for Mach-O/ELF/COFF/XCOFF, ORC shared object-format helpers such as `isMachOInitializerSection`, `isELFInitializerSection`, `isCOFFInitializerSection`, and `JITSymbolFlags::fromObjectSymbol`.
- Integration role: lets ORC understand what symbols/materialization side effects an object file provides before actually linking it.
- Risks: format policies differ materially: Mach-O strips `Exported` for linker-private `l*` names, ELF maps `STB_GNU_UNIQUE` to weak, COFF infers weakness from COMDAT selection; XCOFF initializer detection is explicitly TODO.
- Study notes: the synthetic init symbol is key: it marks “materialization has side effects” even when no ordinary symbol directly represents static initialization.
