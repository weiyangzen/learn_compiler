# Research: sources/llvm-project/llvm/lib/Support/HexagonAttributes.cpp

Source group: `group-006387-4405701fe0bf`
Grouped report: `Docs/researches/groups/group-006387-4405701fe0bf_research.md`

## `sources/llvm-project/llvm/lib/Support/HexagonAttributes.cpp`
- Purpose/integration: declares the Hexagon ELF attribute tag-name table consumed by generic ELF attribute helpers/parsers.
- Key symbols/deps/risks/study notes: `TagData[]` defines `Tag_arch`, `Tag_hvx_arch`, etc.; `constexpr TagNameMap HexagonAttributeTags` is returned by `getHexagonAttributeTags()`. This is pure metadata, but parser/display fidelity depends on this table matching the enum definitions exactly.
