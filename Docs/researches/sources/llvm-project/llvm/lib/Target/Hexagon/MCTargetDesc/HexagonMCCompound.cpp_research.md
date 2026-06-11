# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCCompound.cpp

Source group: `group-006517-650586a56eff`
Grouped report: `Docs/researches/groups/group-006517-650586a56eff_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCCompound.cpp`
Recognizes specific two-instruction packet patterns and replaces them with compound instructions, mainly compare/testbit plus jump forms and transfer/set plus jump forms. Core symbols are the opcode lookup tables, `getCompoundCandidateGroup`, `getCompoundOp`, `getCompoundInsn`, `lookForCompound`, and `HexagonMCInstrInfo::tryCompound`; it depends on `HexagonMCShuffler` to validate the rewritten packet. Risks: the matcher is narrow and order-sensitive, several immediate paths assume `evaluateAsAbsolute` succeeds, and compounding is rolled back only when reshuffling proves the transformed packet invalid.
