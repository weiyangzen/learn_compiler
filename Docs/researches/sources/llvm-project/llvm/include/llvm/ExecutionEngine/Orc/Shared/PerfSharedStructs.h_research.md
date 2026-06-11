# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Shared/PerfSharedStructs.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Shared/PerfSharedStructs.h`
Purpose: defines perf JIT-interface record PODs and their SPS serialization. Important symbols/config: `PerfJITRecordType`, `PerfJITCodeLoadRecord`, `PerfJITDebugInfoRecord`, `PerfJITCodeUnwindingInfoRecord`, and `PerfJITRecordBatch` batch profiler payloads. Dependencies/integration: used to send perf-compatible metadata across ORC transport/wrapper boundaries. Risks/study notes: comments say some perf record kinds are never emitted, so consumers should not assume full perf spec coverage; string-heavy records also make serialization size and ownership worth checking in implementations.
