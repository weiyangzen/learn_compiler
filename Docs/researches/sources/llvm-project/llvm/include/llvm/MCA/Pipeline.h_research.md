# Research: sources/llvm-project/llvm/include/llvm/MCA/Pipeline.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/MCA/Pipeline.h`
Purpose: top-level ordered stage container that runs the simulated backend cycle by cycle. Important symbols: `State` (`Created/Started/Paused`), owned `Stages`, listener set, cycle counter, `appendStage`, `run`, `addEventListener`, and internal `runCycle/hasWorkToProcess/notifyCycle*`. Dependencies: `Stage.h`, `HWEventListener`, LLVM `Error/Expected`. Integration role: orchestrates stage lifecycle and global cycle notifications; this is the main execution driver for llvm-mca analyses. Risks/study notes: pausing is part of control flow, so callers must handle `Expected<unsigned>`/error semantics instead of assuming straight-line completion.
