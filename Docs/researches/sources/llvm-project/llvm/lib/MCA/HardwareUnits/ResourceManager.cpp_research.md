# Research: sources/llvm-project/llvm/lib/MCA/HardwareUnits/ResourceManager.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/MCA/HardwareUnits/ResourceManager.cpp`
- Purpose: tracks processor resource units/groups, buffer reservations, dispatch hazards, selection strategy, and per-cycle release.
- Important symbols: `ResourceStrategy`, `DefaultResourceStrategy`, `ResourceState`, `ResourceManager::checkAvailability`, `issueInstructionImpl`, `fastIssueInstruction`, `cycleEvent`, `reserveBuffers`, `releaseBuffers`.
- Dependencies/integration: built from `MCSchedModel` resource tables and masks from `computeProcResourceMasks`; used by `Scheduler` and `InOrderIssueStage` to model issue/dispatch resource pressure.
- Risks/study notes: partially overlapping groups are handled with a two-phase selection algorithm and temporary `AvailableUnits`; that logic is correctness-sensitive. BufferSize semantics matter: `-1` means unbuffered/out-of-order resource, `0` is dispatch hazard, `>0` buffered. Group/resource masks must stay consistent with `Support.cpp`.
