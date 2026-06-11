# Research: sources/llvm-project/llvm/include/llvm/MCA/Stages/InstructionTables.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/MCA/Stages/InstructionTables.h`
Purpose: custom stage for generating instruction-table style output rather than normal pipeline progression. Important symbols: stored `MCSchedModel`, `UsedResources`, precomputed resource `Masks`, and constructor-side `computeProcResourceMasks` plus debug dump. Dependencies: `Scheduler.h` for `ResourceUse`, `Support.h`, `Debug.h`. Integration role: likely walks instructions and materializes per-instruction scheduling/resource tables for the `-instruction-tables` mode. Risks/study notes: behavior depends on support-mask computation; the header shows no stateful pipeline semantics beyond one-shot execution.
