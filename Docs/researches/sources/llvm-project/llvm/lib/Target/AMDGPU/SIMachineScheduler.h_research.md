# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIMachineScheduler.h

Source group: `group-006460-2d43fd62cb00`
Grouped report: `Docs/researches/groups/group-006460-2d43fd62cb00_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIMachineScheduler.h`
- Purpose: public structure declarations for the AMDGPU custom machine scheduler implemented in `SIMachineScheduler.cpp`.
- Important symbols:
  - `SIScheduleCandReason`: normalized explanation categories for candidate selection (`RegUsage`, `Latency`, `Successor`, `Depth`, `NodeOrder`).
  - `SISchedulerCandidate`: base record for both instruction and block candidate comparison, including repeat-reason tracking.
  - `SIScheduleBlock`: encapsulates an SUnit cluster, its ready list, reg-pressure state, live-in/live-out sets, predecessor/successor block graph edges, and per-block scheduling API.
  - `SIScheduleBlockCreator`: owns block-coloring/topological-sort logic and caches per-variant block decompositions.
  - `SIScheduleBlockScheduler`: schedules ready blocks while tracking live virtual registers and predicted pressure impact.
  - `SIScheduleDAGMI`: AMDGPU-specific `ScheduleDAGMILive` subclass exposing helpers used by block creation/scheduling.
- Dependencies/config:
  - Directly depends on LLVM machine scheduling, register pressure, and schedule DAG headers.
  - Uses STL/ADT containers (`vector`, `set`, `map`, `unique_ptr`) and target-specific forward declarations (`SIInstrInfo`, `SIRegisterInfo`).
- Integration role:
  - Declares the separation of concerns used by the implementation: DAG wrapper, block builder, block scheduler, and top-level orchestrator (`SIScheduler`).
  - Exposes scheduling variant enums that define the policy search space used by `SIScheduleDAGMI::schedule()`.
- Risks / sharp edges:
  - Several APIs return mutable references to internal sets/vectors (`getInRegs`, `getOutRegs`, `getInternalAdditionalRegUsage`), so invariants are mostly convention-based.
  - `tryCandidateBottomUp` is declared in `SIScheduleBlock` but not visible in the provided `.cpp`; if unused, it signals dead or partial interface surface.
  - Comments repeatedly say pressure/accounting is approximate; consumers should not treat block statistics as exact.
- Study notes:
  - This header is useful as the index into the scheduler design. Start here to understand object boundaries, then map each class to the implementation sections in `SIMachineScheduler.cpp`.
