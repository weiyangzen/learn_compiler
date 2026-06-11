# Research: sources/llvm-project/llvm/lib/CodeGen/FEntryInserter.cpp

Source group: `group-006277-51a990bc2a7b`
Grouped report: `Docs/researches/groups/group-006277-51a990bc2a7b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/FEntryInserter.cpp`
- Purpose: inserts a `TargetOpcode::FENTRY_CALL` pseudo at function entry when the IR function carries `fentry-call="true"`.
- Important symbols/config: `FEntryInserter::run()` reads the string attribute and inserts into the first machine basic block at `begin()`.
- Dependencies: `MachineFunction`, `TargetInstrInfo`, `BuildMI`, and both machine pass manager styles.
- Integration role: tiny machine pass for patchable prologue instrumentation.
- Risks: behavior is all-or-nothing on a string attribute check; assumes target later lowers `FENTRY_CALL`.
- Study notes: minimal pass; the interesting part is that instrumentation is represented as a machine pseudo, not emitted directly.
