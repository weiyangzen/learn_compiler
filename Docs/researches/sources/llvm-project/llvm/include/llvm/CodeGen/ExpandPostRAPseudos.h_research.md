# Research: sources/llvm-project/llvm/include/llvm/CodeGen/ExpandPostRAPseudos.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/ExpandPostRAPseudos.h`
- Purpose: required machine pass to expand post-register-allocation pseudos before later consumers like `AsmPrinter`.
- Important symbols: `ExpandPostRAPseudosPass` only exposes `run`; the comment makes expansion mandatory regardless of optimization level.
- Dependencies/integration: new-PM machine pass; sits late in the MIR pipeline after RA.
- Risks/study notes: because later passes assume real instructions, failures here are structurally serious; implementation details determine target hooks and preserved analyses.
