# Research: sources/llvm-project/llvm/lib/CodeGen/TargetSubtargetInfo.cpp

Source group: `group-006315-9ce411b9558b`
Grouped report: `Docs/researches/groups/group-006315-9ce411b9558b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/TargetSubtargetInfo.cpp`
- Purpose: supplies default target-independent implementations for a few `TargetSubtargetInfo` feature toggles.
- Important symbols/configuration:
  - Constructor forwards MC scheduling/subtarget tables to `MCSubtargetInfo`.
  - Defaults:
    - `enableAtomicExpand() -> true`
    - `enableIndirectBrExpand() -> false`
    - `enableMachineScheduler() -> false`
    - `enableJoinGlobalCopies() -> enableMachineScheduler()`
    - `enableRALocalReassignment() -> true`
    - `enablePostRAScheduler() -> getSchedModel().PostRAScheduler`
    - `enablePostRAMachineScheduler() -> enableMachineScheduler() && enablePostRAScheduler()`
    - `useAA() -> false`
    - `mirFileLoaded()` is a no-op hook.
- Dependencies:
  - Minimal; mostly defers to inherited `MCSubtargetInfo` data and `MachineFunction`.
- Integration role:
  - Establishes conservative baseline behavior for targets that do not override these scheduling/codegen capability hooks.
  - `TargetPassConfig` and other pipeline code rely on these methods when deciding whether to enable scheduler-related passes or expansion behavior.
- Risks:
  - Defaults are intentionally conservative; targets that forget to override may silently miss scheduler or AA-based optimizations.
  - `enablePostRAMachineScheduler` depends on both the target hook and the MC schedule model bit, so behavior can differ if only one side is configured.
- Study notes:
  - Small file, but important as the policy root for target subclasses. It is best read alongside callers such as `TargetPassConfig`.
