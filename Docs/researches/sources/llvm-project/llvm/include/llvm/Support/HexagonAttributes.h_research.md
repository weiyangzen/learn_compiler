# Research: sources/llvm-project/llvm/include/llvm/Support/HexagonAttributes.h

Source group: `group-006234-d5afc15a868e`
Grouped report: `Docs/researches/groups/group-006234-d5afc15a868e_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/HexagonAttributes.h`
Purpose: defines Hexagon ELF attribute tag identifiers and exposes a tag-name map lookup.

Important symbols/configuration: `HexagonAttrs::getHexagonAttributeTags()` returns the `TagNameMap`. `AttrType` enumerates known tags: `ARCH`, `HVXARCH`, `HVXIEEEFP`, `HVXQFLOAT`, `ZREG`, `AUDIO`, `CABAC`.

Dependencies/integration: used by `HexagonAttributeParser` and likely ELF/object tooling that needs symbolic names for Hexagon-specific attributes.

Risks: the enum values are ABI/protocol-facing and must match actual Hexagon ELF attribute encodings. The header alone does not document semantics of each tag value.

Study notes: small but target-specific ABI metadata surface; useful when tracing how LLVM decodes architecture attributes from object files.
