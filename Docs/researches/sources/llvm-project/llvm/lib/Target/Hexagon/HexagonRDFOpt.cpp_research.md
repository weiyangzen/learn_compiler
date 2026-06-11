# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonRDFOpt.cpp

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonRDFOpt.cpp`
Purpose: RDF-based post-RA optimization pass combining copy propagation (`HexagonCP`) and dead code elimination (`HexagonDCE`) on a `DataFlowGraph` built from machine code with no virtual registers. Important behavior: `HexagonCP::interpretAsCopy` treats `A2_tfr`, zero-add `A2_addi`, and `A2_combinew` as copy/equality relations; `HexagonDCE::rewrite` can convert post-increment loads/stores into offset forms when the update def is dead.

Dependencies/integration: requires dominator tree and dominance frontier, uses `RDFGraph`, `RDFLiveness`, `RDFCopy`, and `RDFDeadCode`, and recomputes live-ins/kills after changes. Risks/study notes: `runOnMachineFunction` returns `false` unconditionally even if `Changed` is true, which means pass-manager change reporting is suppressed; the pass is gated by command-line limits (`hexagon-rdf-limit`, `rdf-bb-limit`) and assumes no-vreg machine code.
