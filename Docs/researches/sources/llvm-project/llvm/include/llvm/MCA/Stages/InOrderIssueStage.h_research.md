# Research: sources/llvm-project/llvm/include/llvm/MCA/Stages/InOrderIssueStage.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/MCA/Stages/InOrderIssueStage.h`
Purpose: alternative execution stage for in-order pipelines. Important symbols: `StallInfo` with explicit stall kinds, internal `ResourceManager`, `RegisterFile`, `CustomBehaviour`, `LSUnitBase`, issued-instruction tracking, carried-over multi-cycle issue state, and ordered writeback guard `LastWriteBackCycle`. Dependencies: `CustomBehaviour`, `ResourceManager`, `SourceMgr`, `Stage`, forward-declared LSU/PRF. Integration role: bypasses the OoO scheduler/RCU split and simulates simpler in-order issue, execution, stall reporting, and retirement. Risks/study notes: stall categorization is explicit and externally visible; correctness depends on ordered writeback bookkeeping and custom behavior hooks.
