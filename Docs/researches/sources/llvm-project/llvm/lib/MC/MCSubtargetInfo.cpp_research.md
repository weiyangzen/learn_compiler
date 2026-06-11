# Research: sources/llvm-project/llvm/lib/MC/MCSubtargetInfo.cpp

Source group: `group-006362-126049380eab`
Grouped report: `Docs/researches/groups/group-006362-126049380eab_research.md`

## `sources/llvm-project/llvm/lib/MC/MCSubtargetInfo.cpp`
- Purpose: computes and mutates subtarget feature state from CPU/tune CPU/feature strings; helpers `Find`, `SetImpliedBits`, `ClearImpliedBits`, and `ApplyFeatureFlag` maintain transitive feature implications, while `InitMCProcessorInfo` also selects the scheduling model.
- Integration/risk/study notes: depends on sorted `ProcNames`, `ProcDesc`, and `ProcFeatures` tables plus scheduling/itinerary data; help text is emitted once via stderr, unrecognized CPUs/features are usually ignored with diagnostics rather than hard failure, and several cache/prefetch query methods are intentional defaults for target overrides.
