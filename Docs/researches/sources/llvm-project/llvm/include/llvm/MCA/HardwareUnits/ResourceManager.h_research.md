# Research: sources/llvm-project/llvm/include/llvm/MCA/HardwareUnits/ResourceManager.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/MCA/HardwareUnits/ResourceManager.h`
Purpose: manages processor resource units/groups, their buffers, and allocation strategy during issue. Important symbols: `ResourceStateEvent`, pluggable `ResourceStrategy` and `DefaultResourceStrategy`, `ResourceState` with masks/ready bits/buffer semantics, and `ResourceManager` APIs for dispatch checks, buffer reservation, resource reservation, issue selection, and cycle-based freeing. Dependencies: `MCSchedule.h`, `Instruction.h` for `InstrDesc`, `Support.h` for `ReleaseAtCycles`, ADT containers. Integration role: scheduler delegates all pipeline-resource availability and unit selection to this type; emitted `ResourceRef`/release timing later feeds event listeners and pressure analysis. Risks/study notes: resource masks encode both identity and group composition; partially overlapping groups require the slower `issueInstructionImpl`, so correctness depends on mask construction and overlap metadata from `InstrDesc`.
