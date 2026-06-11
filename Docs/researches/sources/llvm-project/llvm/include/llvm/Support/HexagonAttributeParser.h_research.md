# Research: sources/llvm-project/llvm/include/llvm/Support/HexagonAttributeParser.h

Source group: `group-006234-d5afc15a868e`
Grouped report: `Docs/researches/groups/group-006234-d5afc15a868e_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/HexagonAttributeParser.h`
Purpose: declares a Hexagon-specific ELF compact attribute parser.

Important symbols/configuration: `HexagonAttributeParser` derives from `ELFCompactAttrParser`. `DisplayHandler` maps `HexagonAttrs::AttrType` tags to member parsing/display routines. `handler(uint64_t Tag, bool &Handled)` is overridden; `DisplayRoutines[]` is the static dispatch table. Constructors bind the Hexagon tag-name map and vendor string `"hexagon"`.

Dependencies/integration: depends on `ELFAttrParserCompact.h` base behavior and `HexagonAttributes.h` tag definitions. Optional `ScopedPrinter` integration suggests this parser formats decoded attributes for tools like object-file inspectors.

Risks: actual attribute-specific handlers are not visible here, so behavior for unsupported tags is determined out of line. The dispatch table must stay aligned with `HexagonAttributes` enumerators and underlying ELF attribute encoding.

Study notes: this header is mostly wiring. The important relationship is parser subclass + target tag registry.
