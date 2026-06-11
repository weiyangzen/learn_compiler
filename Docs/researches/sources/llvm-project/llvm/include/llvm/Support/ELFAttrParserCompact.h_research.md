# Research: sources/llvm-project/llvm/include/llvm/Support/ELFAttrParserCompact.h

Source group: `group-006232-e67690ded611`
Grouped report: `Docs/researches/groups/group-006232-e67690ded611_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/ELFAttrParserCompact.h`
- Purpose: abstract base for parsing compact ELF build attributes with optional pretty-printing and attribute lookup.
- Important symbols: `ELFCompactAttrParser`, pure-virtual `handler`, `integerAttribute`, `stringAttribute`, `parse`, `getAttributeValue`, `getAttributeString`, internal maps `attributes` and `attributesStr`.
- Dependencies: `ArrayRef`, `Compiler.h`, `DataExtractor`, `ELFAttributeParser`, `ELFAttributes`, `Error`, `optional`, `unordered_map`.
- Integration role: reusable parser skeleton for vendor-specific compact attribute sections; subclasses provide tag handling through `handler`.
- Risks: destructor force-consumes `cursor.takeError()` via boolean cast, so unhandled cursor errors are suppressed rather than surfaced at destruction; implementation relies on `DataExtractor` cursor discipline.
- Study notes: vendor string, tag-name map, and `ScopedPrinter` are the visible extension points; this header stores parsed results in-memory for later querying.
