# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonShuffler.cpp

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonShuffler.cpp`
- Purpose: core Hexagon packet legality and slot-allocation engine.
- Important symbols: `HexagonBid`/`HexagonUnitAuction` for slot contention, `HexagonCVIResource` and `checkHVXPipes` for HVX resource validation, `GetPacketSummary`, `restrictStoreLoadOrder`, `restrictBranchOrder`, `restrictPreferSlot3`, `ValidPacketMemoryOps`, and `shuffle`.
- Dependencies/integration: depends on `HexagonMCInstrInfo` for slot masks, types, reserved slots, branch detection, memory classification, and slot requirements; used by MC shuffler and packet canonicalization.
- Risks/study notes: legality is a layered mix of static masks, per-packet restrictions, and post-auction HVX validation; many rules are encoded as special-case opcode/type checks, especially for memory ordering and gathers; diagnostic behavior depends on `ReportErrors` and captured `SMLoc`s.
