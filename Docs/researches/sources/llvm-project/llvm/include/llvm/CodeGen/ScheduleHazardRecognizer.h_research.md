# Research: sources/llvm-project/llvm/include/llvm/CodeGen/ScheduleHazardRecognizer.h

Source group: `group-006179-c34213262915`
Grouped report: `Docs/researches/groups/group-006179-c34213262915_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/ScheduleHazardRecognizer.h`

- Purpose: defines the abstract hazard recognizer interface used by schedulers to model issue restrictions, structural hazards, and required noops.
- Important symbols: `ScheduleHazardRecognizer`, `HazardType` (`NoHazard`, `Hazard`, `NoopHazard`), and `MaxLookAhead`.
- Key behavior: default implementation is mostly inert: disabled when `MaxLookAhead == 0`, no issue limit, all instructions hazard-free, and noop emission just advances cycles.
- Dependencies: only forward declarations of `MachineInstr` and `SUnit`; this is a pure scheduling contract layer.
- Integration role: schedulers query `getHazardType`, `ShouldPreferAnother`, `atIssueLimit`, and advance/recede cycles as they simulate top-down or bottom-up issue.
- Risks: clients may special-case `isEnabled()`/`MaxLookAhead == 0`; comments note one legacy mismatch, that the PostRA scheduler ignores the fake-recognizer shortcut.
- Study notes: the dual `EmitInstruction`/`PreEmitNoops` overloads for `SUnit` and `MachineInstr` show reuse outside strict DAG scheduling.
