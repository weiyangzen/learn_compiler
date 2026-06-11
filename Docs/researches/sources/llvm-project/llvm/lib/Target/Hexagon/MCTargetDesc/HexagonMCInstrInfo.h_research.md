# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCInstrInfo.h

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCInstrInfo.h`
- Purpose: public declaration layer for Hexagon MC packet/instruction helpers plus bundle flag constants.
- Important symbols/config: bundle flag masks (`innerLoopMask`, `outerLoopMask`, `memReorderDisabledMask`, `noShuffleMask`), `DuplexCandidate`, `PacketIterator`, `PredicateInfo`, and the broad API surface for querying TSFlags-derived properties.
- Dependencies/integration: included by shuffler/target-desc code; exposes ABI-like constants such as `bundleInstructionsOffset` and packet sizing APIs that other Hexagon MC components must agree on.
- Risks/study notes: the header is the contract for many free functions implemented elsewhere (`deriveSubInst`, duplex pairing helpers, `tryCompound`), so understanding call graph requires chasing multiple translation units; spelling error `getDuplexPossibilties` is part of the API and therefore sticky.
