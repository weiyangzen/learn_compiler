# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64MachineScheduler.h

Source group: `group-006405-e3eedcee3c52`
Grouped report: `Docs/researches/groups/group-006405-e3eedcee3c52_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64MachineScheduler.h`
- Purpose: declares the AArch64 post-RA scheduling strategy wrapper.
- Important symbols/config: `AArch64PostRASchedStrategy` subclasses `PostGenericScheduler` and overrides only `tryCandidate`.
- Dependencies: only includes `MachineScheduler.h`.
- Integration role: thin declaration layer enabling AArch64 target code to instantiate the custom strategy.
- Risks: none visible beyond the behavior implemented in the `.cpp`.
- Study notes: all substantive logic lives in the implementation file.
