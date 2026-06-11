# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MultiHazardRecognizer.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MultiHazardRecognizer.h`
- Purpose: composite `ScheduleHazardRecognizer` that delegates to multiple recognizers.
- Important symbols: `MultiHazardRecognizer`, `AddHazardRecognizer`, overrides for issue-limit, hazard query, emit/noop/cycle methods.
- Dependencies: `ScheduleHazardRecognizer`, `MachineInstr`, `SUnit`, `SmallVector`.
- Integration role: lets targets or schedulers combine several independent hazard models behind the standard hazard-recognizer interface.
- Risks: combined policy semantics are not visible here; ordering/conflict resolution across recognizers matters.
- Study notes: conceptually simple adapter; implementation determines whether it uses any/all/max semantics for hazards and noops.
