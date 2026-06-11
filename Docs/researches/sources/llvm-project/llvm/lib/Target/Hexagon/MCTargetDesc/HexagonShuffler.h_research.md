# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonShuffler.h

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonShuffler.h`
- Purpose: declares shuffler data structures for core-slot/HVX-slot modeling and packet reordering.
- Important symbols: `HexagonResource`, `HexagonCVIResource`, `HexagonInstr`, `HexagonShuffler::HexagonPacketSummary`, and utility APIs like `HasInstWith`, `append`, `check`, `shuffle`.
- Dependencies/integration: forms the in-memory representation the MC wrapper populates from `MCInst` bundles; uses packet-size constants from `HexagonMCTargetDesc.h`.
- Risks/study notes: `HexagonPacketSummary` is the main state carrier for legality rules; reading the implementation is necessary to understand what each count/mask means because the header exposes names but not semantics.
