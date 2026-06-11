# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/GCNIterativeScheduler.cpp

Source group: `group-006449-35878d704c2b`
Grouped report: `Docs/researches/groups/group-006449-35878d704c2b_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/GCNIterativeScheduler.cpp`
- Implements the region-based “meta-scheduler” for AMDGPU, built on `ScheduleDAGMILive`. It collects schedulable regions, computes their pressure, tries alternate schedules, and commits the best acceptable one.
- Debug-only helpers `printRegion`, `printLivenessInfo`, `printSchedResult`, and `printSchedRP` expose the intended analysis workflow: inspect region boundaries, live-in/live-out pressure, then compare before/after pressure.
- `swapIGLPMutations` conditionally replaces DAG mutations with IGLP-specific mutations when mutation-only instructions are present, so DAG construction is scheduling-phase-sensitive.
- Nested RAII helpers matter: `BuildDAG` constructs and tears down a per-region DAG and collects top/bottom roots; `OverrideLegacyStrategy` temporarily swaps in a legacy `MachineSchedStrategy`, schedules, and can restore original region order if the result is rejected.
- `scheduleRegion` is the commit path: it physically reorders `MachineInstr`s, updates `LiveIntervals`, clears/recomputes undef/dead lane liveness metadata, and re-interleaves debug values when needed.
- Strategy flows are distinct: `scheduleMinReg` uses `makeMinRegSchedule`, `scheduleLegacyMaxOccupancy` can try occupancy improvement then run legacy scheduling (sometimes twice), and `scheduleILP` uses `makeGCNILPScheduler` but rejects schedules that drop below target occupancy unless a saved min-reg schedule is available.
- Integration role: this file is the coordinator between DAG construction, pressure modeling (`GCNRegPressure` / `GCNUpwardRPTracker`), alternative scheduling algorithms, and occupancy constraints stored in `SIMachineFunctionInfo`.
- Risks/study notes: there are explicit comments about `placeDebugValues` incorrectly mutating `RegionEnd`, so region bookkeeping is fragile. The code optimizes under occupancy constraints rather than pure throughput, meaning “better-looking” schedules may be intentionally discarded.
