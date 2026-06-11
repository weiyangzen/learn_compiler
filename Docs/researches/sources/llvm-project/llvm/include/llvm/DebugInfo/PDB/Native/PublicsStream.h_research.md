# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/PublicsStream.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/PublicsStream.h`
Reader for the public-symbol stream, layered over `GlobalsStream` hashing infrastructure. Important members are `PublicsTable`, `AddressMap`, `ThunkMap`, `SectionOffsets`, and `Header`; `findByAddress` is the key lookup API and explicitly handles duplicate-address cases such as ICF. Dependencies include mapped block streams, `SymbolStream`, `PublicSym32`, and raw public-stream types. Integration-wise this supports fast public symbol resolution from addresses. Risk/study note: address maps return the first matching symbol only, so identical-code-folding ambiguity is a documented limitation.
