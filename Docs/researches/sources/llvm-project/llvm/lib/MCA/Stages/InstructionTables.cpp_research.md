# Research: sources/llvm-project/llvm/lib/MCA/Stages/InstructionTables.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/MCA/Stages/InstructionTables.cpp`
- Purpose: emits theoretical instruction resource usage without running the dynamic pipeline.
- Important symbols: `InstructionTables::execute`, `UsedResources`.
- Dependencies/integration: reads `InstrDesc::Resources`, expands groups into individual `ResourceRef`/`ReleaseAtCycles` distributions, and sends a fake `HWInstructionIssuedEvent`.
- Risks/study notes: distribution across group members is uniform and static; it is not the same as dynamic scheduler choice. Useful for table/report generation rather than timing simulation.
