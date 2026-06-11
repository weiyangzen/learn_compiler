# Research: sources/llvm-project/llvm/lib/Support/HexagonAttributeParser.cpp

Source group: `group-006387-4405701fe0bf`
Grouped report: `Docs/researches/groups/group-006387-4405701fe0bf_research.md`

## `sources/llvm-project/llvm/lib/Support/HexagonAttributeParser.cpp`
- Purpose/integration: Hexagon-specific dispatch layer over compact ELF attribute parsing.
- Key symbols/deps/risks/study notes: static `DisplayRoutines[]` maps selected `HexagonAttrs::*` tags to `ELFCompactAttrParser::integerAttribute`; `handler()` linearly searches the table, invokes the member-function pointer, and sets `Handled`. Coverage is explicit and narrow: unlisted tags fall through untouched, so new Hexagon attributes require table extension.
