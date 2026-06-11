# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/PublicsStream.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/PublicsStream.cpp`
- Parses the publics stream: fixed header, serialized GSI hash table, address map, thunk map, and optional section map.
- `findByAddress()` is the operational feature here, using `AddressMap` plus `SymbolStream` deserialization of `S_PUB32` records to find an exact `(segment, offset)` match.
- Integration is with `SymbolCache` public-symbol lookup. Risk: the stream parser is explicitly incomplete regarding some internal structures; malformed non-`S_PUB32` entries are treated as likely corruption and short-circuit search.
