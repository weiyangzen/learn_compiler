# Research: sources/llvm-project/llvm/lib/MCA/Stages/MicroOpQueueStage.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/MCA/Stages/MicroOpQueueStage.cpp`
- Purpose: models an intermediate micro-op queue/decoder throughput stage between fetch and dispatch.
- Important symbols: constructor parameters `Size`, `IPC`, `ZeroLatencyStage`; `execute`, `moveInstructions`, `cycleStart`, `cycleEnd`.
- Dependencies/integration: buffers `InstRef` objects in a circular queue and enforces both queue capacity and max-per-cycle insertion rate.
- Risks/study notes: movement timing depends on `IsZeroLatencyStage`: either at cycle start or cycle end. Queue slots are consumed in normalized-uop units, so ring-buffer indexing must stay aligned with instruction micro-op counts.
