# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/RawTypes.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/RawTypes.h`
Defines the packed/raw structs that mirror DBI/TPI/GSI/string-table and source-header on-disk layouts. Important symbols include `SectionContrib`, `DbiStreamHeader`, `ModuleInfoHeader`, `PublicsStreamHeader`, `TpiStreamHeader`, `InfoStreamHeader`, `PDBStringTableHeader`, and injected-source headers, plus bitfield-mask helper structs like `DbiFlags` and `DbiBuildNo`. Dependencies are endian wrappers and CodeView GUID/type records; integration-wise this is the ABI contract for raw parsing and writing. Risk/study note: padding, field sizes, and explicit `static_assert`s show these layouts are serialization-critical.
