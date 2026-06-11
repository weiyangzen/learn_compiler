# Research: sources/llvm-project/llvm/lib/Target/Hexagon/RDFCopy.cpp

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/RDFCopy.cpp`
- Purpose: RDF-based copy propagation over physical-register dataflow graphs.
- Important symbols: `interpretAsCopy` currently recognizes `TargetOpcode::COPY`; `recordCopy`, `updateMap`, `scanBlock`, and `run` build copy/reaching-def maps, then rewrite uses when the source reaching definition matches.
- Dependencies/integration: relies on RDF graph/liveness/register APIs (`DataFlowGraph`, `RegisterRef`, `PhysicalRegisterInfo`), dominator traversal, and machine-instr mutation.
- Risks/study notes: only physical tracked registers of identical minimal reg classes are propagated; tied operands, phi/fixed refs, and differing reaching defs block substitution; debug-only `rdf-cp-limit` can perturb behavior during investigation.
