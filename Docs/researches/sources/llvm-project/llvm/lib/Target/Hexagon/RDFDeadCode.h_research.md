# Research: sources/llvm-project/llvm/lib/Target/Hexagon/RDFDeadCode.h

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/RDFDeadCode.h`
- Purpose: declares the RDF dead-code eliminator and its public workflow (`collect` then `erase`).
- Important symbols: `DeadNodes`, `DeadInstrs`, `LiveNodes`, `SetQueue`, `isLiveInstr`.
- Dependencies/integration: designed as a reusable helper for passes that may want to transform some dead instructions before final deletion.
- Risks/study notes: comments explicitly describe a two-phase customization model; consumers should not assume `collect` deletes anything.
