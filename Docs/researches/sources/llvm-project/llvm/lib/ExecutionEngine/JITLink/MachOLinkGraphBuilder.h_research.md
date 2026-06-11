# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/MachOLinkGraphBuilder.h

Source group: `group-006333-b422aeded87a`
Grouped report: `Docs/researches/groups/group-006333-b422aeded87a_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/MachOLinkGraphBuilder.h`
Declares the reusable base for Mach-O graph construction, including normalized section/symbol containers, lookup helpers by section/symbol index/address, custom section parsing hooks, and the abstract `addRelocations()` extension point. Important data members are `IndexToSection`, `IndexToSymbol`, `CustomSectionParserFunctions`, `CommonSection`, and `SubsectionsViaSymbols`; canonical symbols per section back relocation/address lookup. Dependencies include `JITLink.h`, `llvm/Object/MachO.h`, `EHFrameSupportImpl.h`, and generic JITLink utilities. Risks/study notes: symbol objects are bump-allocated and intentionally non-movable; `setCanonicalSymbol` assumes duplicate addresses only arise from empty-section placeholders, and `findSymbolByAddress` uses inclusive end checks, so off-by-one behavior is worth tracing in relocation consumers.
