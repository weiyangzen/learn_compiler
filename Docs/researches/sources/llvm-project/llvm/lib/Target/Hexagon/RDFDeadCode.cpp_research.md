# Research: sources/llvm-project/llvm/lib/Target/Hexagon/RDFDeadCode.cpp

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/RDFDeadCode.cpp`
- Purpose: RDF-based dead code elimination by computing live ref nodes from observable side effects and then erasing dead refs/instructions.
- Important symbols: `isLiveInstr`, work-queue-based `collect`, `processDef`, `processUse`, and `erase`.
- Dependencies/integration: uses RDF graph plus `Liveness`; mutates both the RDF graph and underlying `MachineInstr` list.
- Risks/study notes: liveness root set is deliberately conservative around stores/calls/returns/ordered-memory/reserved registers/regmasks; `erase` sorts uses before defs to make unlinking safe and fast.
