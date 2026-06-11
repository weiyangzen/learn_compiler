# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCInstrInfo.cpp

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCInstrInfo.cpp`
- Purpose: implements Hexagon MC-level packet/instruction utilities: bundle traversal, constant extenders, duplex construction, packet canonicalization, slot/resource queries, predicate/new-value helpers, and bundle flag mutation.
- Important symbols: `Hexagon::PacketIterator` flattens bundles and duplex subinstructions; `canonicalizePacket` runs checker -> compound -> shuffle -> duplex -> padding -> recheck; `isConstExtended` is the main relocation/immediate-extension policy; `slotsConsumed`, `requiresSlot`, `LoopNeedsPadding`, `replaceDuplex`, `predicateInfo` are key integration helpers.
- Dependencies/integration: heavily decodes `MCInstrDesc::TSFlags` via `HexagonII::*` bit positions; depends on `HexagonMCChecker`, `HexagonMCShuffler`, `HexagonMCExpr`, `Hexagon_MC::getArchSubtarget`, and generated opcode/register enums from `HexagonMCTargetDesc`.
- Risks/study notes: many correctness decisions are encoded in flag bits and special opcode lists, so drift with TableGen metadata is high risk; `isConstExtended` mixes symbolic-expression policy, relaxation exclusions, and absolute-value fitting; packet logic assumes bundle operand 0 is flag bits and that duplex/extender instructions occupy bundle entries like normal instructions.
