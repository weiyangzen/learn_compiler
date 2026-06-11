# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/TpiStream.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/TpiStream.cpp`
- Reader for TPI/IPI streams: validates header invariants, loads type-record substream and lazy type collection, optionally loads the separate hash stream with hash values/index offsets/hash adjusters, and supports forward-ref resolution and name-based lookup.
- Key methods are `reload()`, `buildHashMap()`, `findRecordsByName()`, and `findFullDeclForForwardRef()`. Dependencies include `TpiHashing`, `LazyRandomTypeCollection`, and `PDBFile`.
- Integration is central to all native type symbols. Risks: `supportsTypeLookup()` actually tests whether the in-memory `HashMap` has been built, not merely whether a hash stream exists; bucket lookups assume consistent hash data.
