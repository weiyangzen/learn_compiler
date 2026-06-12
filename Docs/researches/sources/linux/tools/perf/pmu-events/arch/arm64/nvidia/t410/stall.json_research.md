# Research: sources/linux/tools/perf/pmu-events/arch/arm64/nvidia/t410/stall.json

## Purpose
This file defines 33 NVIDIA T410 stall-related PMU events. It covers broad frontend/backend stall accounting, slot-level stall attribution, and implementation-specific queues or dispatch resources that prevent useful instruction issue or completion.

## Important APIs/data structures
The JSON entries use `ArchStdEvent`, `EventName`, `EventCode`, and `PublicDescription`. Important names include standard events `STALL_FRONTEND`, `STALL_BACKEND`, `STALL`, `STALL_SLOT_BACKEND`, and `STALL_SLOT_FRONTEND`, plus local events such as `SX_IQ_STALL`, `MX_IQ_STALL`, `LS_IQ_STALL`, `VX_IQ_STALL`, `MCQ_FULL_STALL`, `PRD_DISP_STALL`, and `STALL_SLOT_FRONTEND_WITHOUT_MISPRED`.

## Control flow
Perf's build pipeline imports this JSON into generated event tables. At runtime, perf uses the generated aliases to program counters that attribute cycles or slots to frontend, backend, dispatch, instruction-queue, memory-command-queue, and predicate-dispatch stalls.

## Dependencies
The file depends on standard Arm stall aliases for architectural counters and on T410-specific event codes for the implementation-defined stall breakdown. It also depends on perf's PMU event parser accepting both event-code and standard-event records in one file.

## Integration points
The stall events are consumed alongside `retired.json`, `spec_operation.json`, and common metrics such as IPC or frontend/backend idle ratios. They are especially important for perf stat analysis because they help explain why cycles did not translate into retired instructions.

## Risks
Stall counters are easy to over-interpret because overlapping conditions may not be mutually exclusive and slot-based events may differ from cycle-based events. Mislabeling a vendor event code can lead to incorrect bottleneck attribution in performance analysis.

## Test/build signals
Build signals are valid JSON and successful generated table compilation with no duplicate stall aliases. Runtime signals include `perf list` visibility and stable changes in frontend/backend stall counters under instruction-cache pressure, memory pressure, or branch-misprediction-heavy workloads.
