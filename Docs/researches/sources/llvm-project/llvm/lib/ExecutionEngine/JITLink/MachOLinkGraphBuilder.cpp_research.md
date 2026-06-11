# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/MachOLinkGraphBuilder.cpp

Source group: `group-006333-b422aeded87a`
Grouped report: `Docs/researches/groups/group-006333-b422aeded87a_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/MachOLinkGraphBuilder.cpp`
Builds a generic Mach-O `LinkGraph` from a relocatable object in staged order: normalize sections, normalize symbols, graphify regular/custom sections, then attach relocations via target subclasses. Key routines are `createNormalizedSections`, `createNormalizedSymbols`, `graphifyRegularSymbols`, `graphifyCStringSection`, and `createStandardGraphSymbol`; section/symbol metadata is preserved in `NormalizedSection` / `NormalizedSymbol` and mapped by file index. Dependencies are `object::MachOObjectFile`, `LinkGraph`, Mach-O flag constants, and custom section parser callbacks from subclasses. Risks/study notes: many invariants are enforced with hard errors or asserts (overlapping section ranges, symbol outside section, malformed cstring sections, unsupported `N_PBUD`/`N_INDR`); `getScope(*Name, Type)` is called even for anonymous local section symbols, so safe behavior depends on the earlier external-name guard and actual symbol population.
