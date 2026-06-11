# Research: sources/llvm-project/llvm/lib/ObjectYAML/COFFEmitter.cpp

Source group: `group-006370-882be1c56dbb`
Grouped report: `Docs/researches/groups/group-006370-882be1c56dbb_research.md`

## `sources/llvm-project/llvm/lib/ObjectYAML/COFFEmitter.cpp`
- Purpose: converts YAML COFF/PE descriptions into binary object or PE files.
- Important symbols/config: `COFFParser` preprocesses sections/symbols and builds the COFF string table; `layoutOptionalHeader` and `layoutCOFF` assign file offsets/sizes; `writeCOFF` emits DOS stub, COFF/BigObj headers, PE optional header, sections, relocations, symbols, and string table; `.debug$S/.debug$T/.debug$P/.debug$H` can be synthesized from CodeView YAML.
- Dependencies/integration: depends on COFF YAML model, CodeView helpers, `BinaryStreamWriter`, endian utilities, and `WithColor`; it is the main backend behind `yaml2coff`.
- Risks/study notes: layout logic is stateful and sensitive to alignment, section sizes, overflow relocation handling, and auxiliary symbol counting; some errors use `ErrHandler`, but relocation symbol-name/index conflicts are reported through `WithColor::error()` inside emission; string-table and aux-record sizing are ABI-critical.
