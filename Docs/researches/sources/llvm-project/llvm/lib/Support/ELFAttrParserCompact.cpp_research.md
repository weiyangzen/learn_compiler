# Research: sources/llvm-project/llvm/lib/Support/ELFAttrParserCompact.cpp

Source group: `group-006386-663f1cbf0b47`
Grouped report: `Docs/researches/groups/group-006386-663f1cbf0b47_research.md`

## `sources/llvm-project/llvm/lib/Support/ELFAttrParserCompact.cpp`
- Purpose: parses compact ELF build attributes stored in a single build-attributes subsection.
- Important symbols/config: `ELFCompactAttrParser::parse`, `parseSubsection`, `parseAttributeList`, `parseIndexList`, `integerAttribute`, `stringAttribute`, `parseStringAttribute`, `tagNames`, `cursor`, `DataExtractor de`.
- Dependencies: `ELFAttrParserCompact.h`, `DataExtractor`, `Errc`, `ScopedPrinter`, `ELFAttrs` helpers.
- Integration role: decodes vendor attribute payloads for ELF inspection/reporting and attribute map population.
- Risks: parser is offset/size driven and rejects malformed sizes/tags aggressively; unknown vendor subsections are skipped rather than parsed; index lists terminate on zero or cursor error, so malformed data can truncate lists.
- Study notes: first byte is a required format version; only `Tag_File`, `Tag_Section`, and `Tag_Symbol` scopes are recognized here; even/odd tag numbers default to integer/string decoding when not handled by the target-specific handler.
