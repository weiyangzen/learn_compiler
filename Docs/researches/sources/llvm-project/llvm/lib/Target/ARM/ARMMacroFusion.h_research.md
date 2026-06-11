# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMMacroFusion.h

Source group: `group-006482-0c67b1b72eab`
Grouped report: `Docs/researches/groups/group-006482-0c67b1b72eab_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMMacroFusion.h`
- Purpose: declaration header for ARM macro-fusion DAG mutation factory.
- Important symbols/config:
  - Exposes `std::unique_ptr<ScheduleDAGMutation> createARMMacroFusionDAGMutation();`
  - Comment notes it must be added in `ARMTargetMachine::createMachineScheduler()` to take effect.
- Dependencies:
  - Includes `MachineScheduler.h`.
- Integration role:
  - Thin public entry point for wiring ARM-specific fusion into scheduler construction.
- Risks:
  - No logic here; integration risk is mainly omission by scheduler setup.
- Study notes:
  - Header is minimal by design; real behavior is entirely in the `.cpp`.
