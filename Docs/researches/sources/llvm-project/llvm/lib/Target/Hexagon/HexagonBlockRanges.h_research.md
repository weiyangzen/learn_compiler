# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonBlockRanges.h

Source group: `group-006502-49c16b48b553`
Grouped report: `Docs/researches/groups/group-006502-49c16b48b553_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonBlockRanges.h`
- Purpose: declarations for block-local register range tracking.
- Important symbols/config:
  - `RegisterRef` is a local `(Reg, Sub)` pair; comment notes duplication with other register-ref definitions.
  - `IndexType` models special positions (`None`, `Entry`, `Exit`, `First`) and custom ordering semantics.
  - `IndexRange`, `RangeList`, `InstrIndexMap`, `RegToRangeMap`, and `PrintRangeMap` define the public API.
- Dependencies:
  - Minimal includes; forward declarations for machine/codegen classes keep it lightweight.
- Integration role:
  - Exposes the data model and utility API used by the `.cpp` implementation and any client pass computing block live/dead maps.
- Risks:
  - `IndexType::operator unsigned()` asserts `Index >= First`, so accidental conversion of sentinels is a trap.
  - Comparison operators are intentionally asymmetric around sentinel values; misuse outside this abstraction would be easy.
- Study notes:
  - The header comments are valuable: they explain why `IndexRange` is also reused for dead ranges and why `TiedEnd` exists.
