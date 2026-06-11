# Research: sources/llvm-project/llvm/include/llvm/TableGen/TGTimer.h

Source group: `group-006239-c3a2f5cdc8ff`
Grouped report: `Docs/researches/groups/group-006239-c3a2f5cdc8ff_research.md`

## `sources/llvm-project/llvm/include/llvm/TableGen/TGTimer.h`
- Purpose: thin wrapper around LLVM timers for TableGen phase/backend timing.
- Important symbols:
  - State: `TimingGroup`, `LastTimer`, `BackendTimer`.
  - `startPhaseTiming` creates a `"TableGen"` timer group.
  - `startTimer`/`stopTimer` manage per-phase timing and auto-stop previous timers.
  - `startBackendTimer`/`stopBackendTimer` reserve a special overall backend timer.
  - `stopPhaseTiming` destroys the timer group, which triggers report printing through LLVM timer machinery.
- Dependencies/configuration: built on `llvm::Timer`/`TimerGroup`; lifetime is RAII via `unique_ptr`.
- Integration role: attached to `RecordKeeper` and available to backends for phase instrumentation, especially when `--time-phases` is enabled.
- Risks:
  - Timer semantics depend on call order; starting backend timers and phase timers in the wrong order can suppress or replace prior timing.
  - No explicit thread-safety or nesting model is visible.
- Study notes: very small API. The main thing to trace is who owns it (`RecordKeeper`) and where backends call it.
