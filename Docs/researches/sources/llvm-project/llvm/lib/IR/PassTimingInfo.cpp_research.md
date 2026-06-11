# Research: sources/llvm-project/llvm/lib/IR/PassTimingInfo.cpp

Source group: `group-006352-19aa634f9542`
Grouped report: `Docs/researches/groups/group-006352-19aa634f9542_research.md`

## `sources/llvm-project/llvm/lib/IR/PassTimingInfo.cpp`
Purpose: timing infrastructure for both legacy and new pass managers behind `-time-passes`. Important symbols/configuration: globals `TimePassesIsEnabled`/`TimePassesPerRun`, legacy `PassTimingInfo`, `getPassTimer`, `reportAndResetTimings`, and new-PM `TimePassesHandler` timer-stack/callback logic.
Dependencies/integration: ties into `PassInstrumentationCallbacks`, `TimerGroup`, `ManagedStatic`, and pass IDs/names from registry info. Risks/study notes: nested pass/analysis timing is handled by stopping and restarting parent timers; ignore-list filtering for special passes affects what appears in reports.
