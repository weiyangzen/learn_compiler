# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/DebugInlineeLinesSubsection.h

Source group: `group-006184-4a90721d1215`
Grouped report: `Docs/researches/groups/group-006184-4a90721d1215_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/DebugInlineeLinesSubsection.h`
Purpose: declares the inlinee-line subsection used to map inlined function IDs to file/line origins, optionally with extra file lists. Key symbols are `InlineeLinesSignature`, `InlineeSourceLineHeader`, `InlineeSourceLine`, the stateful `VarStreamArrayExtractor`, `DebugInlineeLinesSubsectionRef`, and writable `DebugInlineeLinesSubsection::Entry`; it depends on `TypeIndex`, `DebugChecksumsSubsection`, and binary stream utilities. This integrates inline call-site metadata with the file-checksum table; risks are extractor state (`HasExtraFiles`) affecting parse semantics, pointer-backed parsed records, and header-visible coupling between `addInlineSite`, `addExtraFile`, and global `ExtraFileCount`.
