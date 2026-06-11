# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCCodeEmitter.h

Source group: `group-006517-650586a56eff`
Grouped report: `Docs/researches/groups/group-006517-650586a56eff_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCCodeEmitter.h`
Declares the Hexagon `MCCodeEmitter` plus the mutable `EmitterState` used while encoding a bundle. The key study point is API shape: bundle-level emission delegates to per-instruction emission, with expression-to-fixup lowering hidden behind `getExprOpValue`/`getFixupNoBits`.
