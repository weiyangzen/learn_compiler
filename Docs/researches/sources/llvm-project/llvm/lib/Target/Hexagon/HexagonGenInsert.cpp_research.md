# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGenInsert.cpp

Source group: `group-006507-b908386f7cf7`
Grouped report: `Docs/researches/groups/group-006507-b908386f7cf7_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGenInsert.cpp`
- Purpose: machine-level optimization pass that synthesizes Hexagon `insert` instructions from existing virtual-register bit compositions, using bit-level value tracking to find “source + inserted slice” decompositions.
- Main pipeline:
  - Remove trivially dead machine code while preserving lifetime markers.
  - Run `BitTracker`/`HexagonEvaluator` to derive register-cell bit provenance.
  - Build register orderings (`BaseOrd`, `CellOrd`), collect candidate insert forms (`IFMap`), compute potentially removable registers, prune candidates, select one candidate per vreg, then emit `S2_insert`/`S2_insertp`.
- Important symbols/configuration:
  - Cutoffs and caps: `insert-vreg-cutoff`, `insert-dist-cutoff`, `insert-max-orl`, `insert-max-ifmap`.
  - Heuristic toggles: `insert-all0`, `insert-has0`, `insert-const`, plus timing flags.
  - Core data types: `RegisterSet`, `RegisterOrdering`, `OrderedRegisterList`, `IFRecord`, `CellMapShadow`.
- Dependencies: `BitTracker`, `HexagonBitTracker`, `MachineDominatorTree`, `MachineRegisterInfo`, and Hexagon register classes/opcodes. The pass works entirely on virtual regs and bit provenance, not on source-level patterns.
- Integration role: late target-specific code-size/dataflow optimization that tries to replace multi-instruction constructions with a single insert while also enabling dead-code fallout.
- Risks:
  - Heuristic-heavy: pruning by use-distance, removable-set coverage, and use-count metrics can change profitability materially.
  - Memory growth is explicitly capped; large functions may stop candidate discovery early.
  - Only integer and double-register classes are considered valid insert domains.
  - Generated inserts may reference registers also being rewritten; correctness depends on the later mass RAUW path in `generateInserts`.
- Study notes: read `findRecordInsertForms`, `computeRemovableRegisters`, `pruneCandidates`, and `selectCandidates` as one algorithm. The pass is more about bit-equivalence and dead-register opportunity than about local instruction pattern matching.
