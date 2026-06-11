# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/XCOFFLinkGraphBuilder.h

Source group: `group-006333-b422aeded87a`
Grouped report: `Docs/researches/groups/group-006333-b422aeded87a_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/XCOFFLinkGraphBuilder.h`
Declares the XCOFF graph builder, with a simple three-phase pipeline (`processSections`, `processCsectsAndSymbols`, `processRelocations`) and tables for section/csect/symbol lookup. Important members are `UndefSection`, `SectionTable`, `CsectTable`, and `SymbolIndexTable`. Dependencies are `JITLink.h`, Orc symbol string pool types, and XCOFF object support. Risks/study notes: the interface is much narrower than the Mach-O builder, reflecting current ppc64-only scope; undefined symbols are represented through a synthetic `*UND*` section.
