# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonOperands.td

Source group: `group-006513-33bd2c5fad22`
Grouped report: `Docs/researches/groups/group-006513-33bd2c5fad22_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonOperands.td`
- Purpose: TableGen operand and immediate predicate definitions for Hexagon asm parsing/selection.
- Important symbols: `f32Imm`, `f64Imm`, `s8_0Imm64Pred`, `s9_0Imm`, `s27_2Imm` with `addSignedImmOperands`, `r32_0ImmPred`, `u9_0ImmPred`, `u64_0Imm`, `n1Const`/`sgp10Const` with custom decoders, and `bblabel`/`bbl`.
- Dependencies: TableGen operand classes, parser match classes, decoder methods, `PatLeaf` predicates using helper predicates like `isInt`/`isUInt`.
- Integration role: shared declarative operand vocabulary for asm parser, decoder, and instruction patterns.
- Risks: semantics of decoder/render methods are elsewhere; immediate predicates here are only as correct as the corresponding backend consumers and instruction encodings.
- Study notes: this file is small but central for mapping textual/SelectionDAG immediates onto Hexagon-specific operand classes.
