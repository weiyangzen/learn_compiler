# Research: sources/llvm-project/llvm/include/llvm/Support/ELFAttrParserExtended.h

Source group: `group-006232-e67690ded611`
Grouped report: `Docs/researches/groups/group-006232-e67690ded611_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/ELFAttrParserExtended.h`
- Purpose: parser for extended ELF build attribute sections with subsection-aware storage and lookup.
- Important symbols: `ELFExtendedAttrParser`, `parse`, subsection storage `SubSectionVec`, tag-name mapping `TagsNamesMap`, and overloads of `getAttributeValue`/`getAttributeString` with optional subsection names.
- Dependencies: `ArrayRef`, `Compiler.h`, `DataExtractor`, `ELFAttributeParser`, `ELFAttributes`, `Error`, `optional`, `vector`.
- Integration role: concrete parser/data store for the richer extended ELF attribute format, unlike the compact parser’s subclass-driven tag handling.
- Risks/study notes: destructor mirrors the compact parser’s silent cursor-error consumption; lookup semantics differ depending on whether the caller specifies a subsection name, so call sites need to know which attribute format they are dealing with.
