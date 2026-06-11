# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCDuplexInfo.cpp

Source group: `group-006517-650586a56eff`
Grouped report: `Docs/researches/groups/group-006517-650586a56eff_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCDuplexInfo.cpp`
Implements duplex eligibility and subinstruction derivation for code-size reduction, with explicit grouping rules (`HSIG_*`), iClass computation, slot/extender restrictions, CPU-version quirks, and a large opcode-to-subinstruction mapping. Important symbols are `opcodeData`, `getDuplexCandidateGroup`, `isOrderedDuplexPair`, `deriveSubInst`, `subInstWouldBeExtended`, and `getDuplexPossibilties`; it integrates with bundle formation and the code emitter’s duplex encoding. Risks/study notes: this is rule-heavy and brittle, many cases rely on absolute immediates and hand-written opcode mappings, and even the public helper name contains a typo (`Possibilties`), which suggests mature-but-fragile legacy code.
