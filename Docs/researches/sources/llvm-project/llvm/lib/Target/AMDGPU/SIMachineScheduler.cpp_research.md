# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIMachineScheduler.cpp

Source group: `group-006460-2d43fd62cb00`
Grouped report: `Docs/researches/groups/group-006460-2d43fd62cb00_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIMachineScheduler.cpp`
- Purpose: implementation of a custom AMDGPU machine scheduler that explicitly models SGPR/VGPR latency-hiding and register-pressure tradeoffs instead of relying on LLVM’s generic scheduler.
- Important symbols / algorithms:
  - `SISched::tryLess` / `tryGreater`: common candidate-comparison helpers that also record decision reasons.
  - `SIScheduleBlock`: schedules instructions within a block. Key routines are `fastSchedule`, `initRegPressure`, `schedule`, `pickNode`, and `nodeScheduled`.
  - `SIScheduleBlockCreator`: partitions SUnits into blocks using coloring heuristics around high-latency ops, dependency shapes, exports, and “no user” tails.
  - `SIScheduleBlockScheduler`: picks block order using a mix of latency-hiding and VGPR-pressure heuristics.
  - `SIScheduleDAGMI::schedule()`: top-level pipeline: build DAG, classify low/high latency SUs, try scheduling variants, keep the best result, then post-adjust with `moveLowLatencies()`.
- Dependencies/config:
  - Uses `SIInstrInfo` for high/low latency classification and EXP detection.
  - Relies on `LiveIntervals`, `RegPressureTracker`, `MachineRegisterInfo`, DAG topological sort, and AMDGPU pressure-set IDs (`SReg_32`, `VGPR_32`).
  - Scheduling variants are hardcoded: combinations of block creation (`LatenciesAlone`, `LatenciesGrouped`, `LatenciesAlonePlusConsecutive`) and block-order strategy (`BlockLatencyRegUsage`, `BlockRegUsageLatency`, `BlockRegUsage`).
- Integration role:
  - This pass sits in the machine scheduling layer after DAG construction and before final instruction order is committed.
  - It mutates the instruction stream transiently in `scheduleInsideBlocks()` to compute correct liveness/pressure for contiguous block regions, then restores MI order to avoid a `LiveIntervals::handleMove` bug before final scheduling.
- Risks / sharp edges:
  - Comments admit expensive and fragile behavior around repeated MI splicing plus `LIS->handleMove`.
  - Several heuristics are approximate: block cost is just `SUnits.size()`, VGPR/SGPR pressure is tracked only for virtual regs, and `moveLowLatencies()` is a post-pass heuristic.
  - Correctness depends on manually restoring/releasing SUnit predecessor counts and excluding out-of-range pseudo nodes.
  - Export grouping is intentionally conservative: one non-export successor dependency disables grouping for all exports in that scan.
- Study notes:
  - The file is best read in three layers: instruction-local scheduling (`SIScheduleBlock`), block formation (`SIScheduleBlockCreator`), and block ordering (`SIScheduleBlockScheduler`).
  - The core AMDGPU-specific idea is to separate low-latency hiding inside blocks from high-latency hiding across blocks while bounding VGPR pressure.
