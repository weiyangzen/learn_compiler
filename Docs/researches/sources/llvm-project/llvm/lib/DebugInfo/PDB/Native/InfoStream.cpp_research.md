# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/InfoStream.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/InfoStream.cpp`
- Parses PDB stream 1 (`InfoStream`) from a `BinaryStream`: reads `InfoStreamHeader`, validates supported `PdbRaw_ImplVer`, loads the `NamedStreamMap`, captures the raw named-stream subbuffer, and decodes trailing `PdbRaw_FeatureSig` values into `Features`/`FeatureSignatures`.
- Key accessors expose signature/age/GUID/version, named-stream lookup, and the raw named-stream-map byte size. Main dependencies are `BinaryStreamReader`, `NamedStreamMap`, and `RawError`; corruption handling is strict, but unknown feature signatures are skipped rather than rejected.
