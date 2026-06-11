# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCCodeEmitter.cpp

Source group: `group-006517-650586a56eff`
Grouped report: `Docs/researches/groups/group-006517-650586a56eff_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCCodeEmitter.cpp`
Encodes Hexagon bundles/duplexes to bytes and chooses relocation fixups for symbolic operands, including `.new` distance encoding and bundle-relative PC addends. Important pieces are the large `ExtFixups`/`StdFixups` tables, `EmitterState`, `parseBits`, `encodeInstruction`, `encodeSingleInstruction`, `getFixupNoBits`, `getExprOpValue`, and `getMachineOpValue`; dependencies include `HexagonMCExpr`, `HexagonFixupKinds`, `HexagonMCInstrInfo`, and generated `HexagonGenMCCodeEmitter.inc`. Risks/study notes: relocation selection is table- and width-driven with many special cases, unsupported combinations are fatal, and emitter correctness depends on maintaining coherent state while walking bundles, duplexes, and extenders.
