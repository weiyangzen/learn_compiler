# Research: sources/llvm-project/llvm/lib/LTO/LTOModule.cpp

Source group: `group-006354-9f960ea6dc81`
Grouped report: `Docs/researches/groups/group-006354-9f960ea6dc81_research.md`

## `sources/llvm-project/llvm/lib/LTO/LTOModule.cpp`
- Purpose: implements the legacy `LTOModule` abstraction for loading bitcode, extracting symbol/linker metadata, and exposing target/platform properties.
- Key symbols: factory/load paths `createFromFile`, `createFromOpenFile`, `createFromBuffer`, `createInLocalContext`, `makeLTOModule`; parsing helpers `parseBitcodeFileImpl`, `parseSymbols`, `parseMetadata`; symbol helpers for ObjC legacy sections and asm globals; query helpers like `isThinLTO`, `createInputFile`, `getDependentLibraryCount`, `hasCtorDtor`.
- Dependencies/integration: uses `IRObjectFile`, `ModuleSymbolTable`, `BitcodeLTOInfo`, `TargetRegistry`, `MachO` CPU helpers, and COFF linker-flag emission. It feeds the legacy LTO code generator and exposes symbol tables to old clients.
- Risks/study notes: symbol extraction includes legacy Mach-O ObjC heuristics keyed off magic section names such as `__OBJC,__class,`; that logic is intentionally format-specific. Local-context creation uses lazy loading to support symbol extraction without full linking. Metadata parsing only emits extra linker flags for COFF targets.
