# Research: sources/llvm-project/llvm/lib/Support/ELFAttrParserExtended.cpp

Source group: `group-006387-4405701fe0bf`
Grouped report: `Docs/researches/groups/group-006387-4405701fe0bf_research.md`

## `sources/llvm-project/llvm/lib/Support/ELFAttrParserExtended.cpp`
- Purpose/integration: parses LLVM’s “extended build attributes” ELF subsection format into `SubSectionVec` and optionally emits a structured dump through `ScopedPrinter`; this is a support-side reader, not a generic ELF attribute parser.
- Key symbols/deps/risks/study notes: `ELFExtendedAttrParser::parse()` drives `DataExtractor`/`Cursor` over versioned records, validates format/version, subsection length, optionality/type bytes, and decodes tag/value pairs as ULEB128 or NTBS; `getAttributeValue/String(BuildAttrSubsectionName, Tag)` and `getTagName()` are lookup helpers over parsed state, while the tag-only overloads intentionally `assert(0)` to force subsection-qualified access. Main risk is correctness around offset math and loop bounds (`BytesAllButAttributes`, subsection end calculation); malformed input returns `createStringError`, but duplicate tags/subsections resolve by first match and unknown tags print numerically.
