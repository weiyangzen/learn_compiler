# Research: sources/llvm-project/llvm/include/llvm/MC/MCInstrDesc.h

Source group: `group-006221-b5227fef6892`
Grouped report: `Docs/researches/groups/group-006221-b5227fef6892_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCInstrDesc.h`
- Purpose and key symbols: table-driven instruction metadata. `MCOperandInfo` describes operand class/type/constraints/flags; `MCInstrDesc` describes opcode shape, defs, implicit uses/defs, scheduling class, size, generic/target flags, and many semantic predicates (`isPseudo`, `isBranch`, `mayLoad`, `isConvergent`, `isAuthenticated`, etc.).
- Integration, risks, study notes: this is the semantic backbone consumed by parsers, analyzers, schedulers, and rewriters. The layout is tightly coupled to tablegen-generated contiguous tables: `operands()` and implicit reg access use pointer arithmetic relative to `this`, so correctness depends on generated binary layout, not ordinary container ownership.
