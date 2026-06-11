# Research: sources/llvm-project/llvm/include/llvm/MCA/Stages/ExecuteStage.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/MCA/Stages/ExecuteStage.h`
Purpose: default execution stage that drives the scheduler, issues ready instructions, handles executed instructions, and emits pressure/resource events. Important symbols: `HWS`, counters for dispatched/issued opcodes, `EnablePressureEvents`, `issueReadyInstructions`, `handleInstructionEliminated`, and notification helpers for issued/executed/pending/ready/resource/buffer events. Dependencies: `Scheduler`, `Instruction`, `Stage`. Integration role: per-cycle scheduler front-end; moves executed instructions to retire and translates scheduler state changes into listener-visible events. Risks/study notes: pressure-event behavior is optional, so analyses depending on `HWPressureEvent` need this stage configured with bottleneck analysis enabled.
