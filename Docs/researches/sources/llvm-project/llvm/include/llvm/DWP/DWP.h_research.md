# Research: sources/llvm-project/llvm/include/llvm/DWP/DWP.h

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/DWP/DWP.h`
Purpose: public API and core data structures for merging split DWARF `.dwo` inputs into a `.dwp`.

Key symbols/config: enums for CU-index overflow policy, `.debug_str_offsets` promotion, DWP section IDs; `DWPWriter` does direct ELF/WASM emission with zero-copy section chunks plus buffered inline data; `DWPStringPool`, `UnitIndexEntry`, `InfoSectionUnitHeader`, `CompileUnitIdentifiers`, `write(...)`, and `parseInfoSectionUnitHeader(...)`. Dependencies/integration: depends on DWARF unit index/context/object file APIs and bypasses MC for scale. Risks/study notes: explicit zero-copy chunking is performance-critical; `SectionData::flushBuffer` preserves interleaving correctness between copied integers and referenced input slices.
