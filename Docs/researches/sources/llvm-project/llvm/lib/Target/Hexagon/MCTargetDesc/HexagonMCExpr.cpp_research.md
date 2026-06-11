# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCExpr.cpp

Source group: `group-006517-650586a56eff`
Grouped report: `Docs/researches/groups/group-006517-650586a56eff_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCExpr.cpp`
Implements the lightweight `HexagonMCExpr` wrapper around an underlying `MCExpr`, mostly delegating relocation evaluation/printing while carrying Hexagon-specific annotation bits like `MustExtend`, `MustNotExtend`, `S27_2_reloc`, and `SignMismatch`. Integration is indirect but important: assembler/parser/emitter code consults these flags when choosing fixups and extender behavior. Risks: invariants are enforced only by asserts, and semantic meaning lives in consumers rather than in this file itself.
