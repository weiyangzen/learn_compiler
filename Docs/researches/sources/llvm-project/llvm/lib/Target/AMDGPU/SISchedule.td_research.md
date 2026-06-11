# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SISchedule.td

Source group: `group-006463-b486672b0cf2`
Grouped report: `Docs/researches/groups/group-006463-b486672b0cf2_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SISchedule.td`
- Purpose: TableGen scheduling model for AMDGPU/SI-family targets. It defines `SchedWrite`/`SchedRead` kinds, machine models, hardware resources, latencies, read advances, and per-generation `InstRW` mappings used by LLVM’s scheduler and `llvm-mca`.
- Important symbols/configuration: `SISchedMachineModel` sets `CompleteModel=1`, `MicroOpBufferSize=1`, `IssueWidth=1`, `PostRAScheduler=1`, and `MispredictPenalty=20`. Resource model is built from `HWBranch`, `HWExport`, `HWLGKM`, `HWSALU`, `HWVMEM`, `HWVALU`, `HWTransVALU`, `HWRC`, `HWXDL`. `SICommonWriteRes` centralizes common write latencies and `ReadAdvance` rules.
- Dependencies: Uses `SIInstrInfo` in `PredicateProlog`, scheduler predicates (`SchedPredicate`, `SchedReadVariant`, `SchedWriteVariant`), and AMDGPU operand enums like `AMDGPU::OpName::*` for MFMA/WMMA format checks.
- Integration role: Provides the scheduling side that instruction definitions consume through `SchedRW`/`InstRW`; per-model blocks (`SIFullSpeedModel`, `GFX10SpeedModel`, `GFX1250SpeedModel`, etc.) specialize latency/resource behavior for each generation and matrix instruction family.
- Risks and study notes: Several comments admit approximations (`FIXME`, guessed barrier latency, “not reflected in MCA”). Regex-based `InstRW` matching is brittle if opcode names change. Dummy writes intentionally set `NumMicroOps = 0` to avoid multi-def instructions looking multi-issue. The biggest thing to study is how the same abstract write (`WriteDouble`, `WriteFloatFMA`, `Write*MAI`, `Write*WMMA`) gets very different timing depending on `SchedModel`.
