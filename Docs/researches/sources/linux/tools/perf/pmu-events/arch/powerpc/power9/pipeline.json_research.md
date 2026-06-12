# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power9/pipeline.json

## Purpose

This file defines 106 POWER9 PMU events grouped under pipeline. It covers completion stalls, dispatch and issue states, instruction completion, run cycles, translation misses and PTEG sources, marked load and translation events, instruction cache no-slot causes, transactional aborts, PMC overflow/saved/rewind state, execution-unit utilization, and memory reload sources.

## Important APIs/Data Structures

The file is a JSON array of event descriptor objects with `EventCode`, `EventName`, and `BriefDescription`.

Important event families include `PM_CMPLU_STALL*` for completion stalls, `PM_ICT_NOSLOT*` for instruction completion table no-slot causes, `PM_DISP_HELD` and `PM_NTC_*` for dispatch and next-to-complete states, `PM_INST_CMPL` and `PM_RUN_CYC` for core execution accounting, `PM_DERAT_*`, `PM_DTLB_MISS`, and `PM_DPTEG_FROM_*` for translation behavior, and `PM_MRK_*` for marked data and translation events.

Execution-unit events such as `PM_DFU_BUSY`, `PM_FXU_IDLE`, `PM_FLOP_CMPL`, `PM_BRU_FIN`, and `PM_VSU_DP_FSQRT_FDIV` provide pipeline utilization and completed-operation signals.

## Control Flow

The file has no executable control flow. Perf's PMU event infrastructure loads and indexes the event descriptors. When a user or metric requests one of these pipeline events, the symbolic name resolves to the listed event code.

The analytical control flow is external: low-level counters such as `PM_RUN_CYC`, `PM_INST_CMPL`, and `PM_CMPLU_STALL_DFU` can be combined into CPI and utilization metrics, while no-slot and dispatch-held events explain frontend or pipeline blocking.

## Dependencies

The file depends on the POWER9 PMU event descriptor schema and hardware support for the event codes. It also depends on consistent definitions of pipeline concepts such as NTC, ICT, completion stalls, dispatch holds, and execution-unit busy or idle state.

POWER9 metrics likely depend heavily on this file because CPI breakdown metrics reference many stall, dispatch, run-cycle, and completed-instruction event names.

## Integration Points

This file integrates raw pipeline counters with high-level POWER9 perf metrics. It supplies foundational events for IPC, CPI, completion-stall decomposition, instruction cache no-slot analysis, branch-unit and floating-point utilization, translation-miss accounting, and marked latency analysis.

It also bridges to memory and translation categories through events such as `PM_DATA_FROM_*`, `PM_DPTEG_FROM_*`, `PM_RADIX_PWC_*`, and marked reload-source counters.

## Risks

The file includes a broad mix of pipeline, memory, translation, PMC management, and marked events. Consumers should interpret the event names and descriptions rather than relying only on the `pipeline.json` category.

The event `PM_DUMMY2_REMOVE_ME` is visibly named as a placeholder or removal candidate. If exposed to users or metrics, it could create confusion and should be treated carefully by validation and documentation tooling.

Stall and no-slot counters are often overlapping or hierarchical. Metric authors need to avoid double-counting when composing CPI breakdowns from these events.

## Test/Build Signals

`jq` parsing succeeds for this source file, and the file contains 106 event records. The discovered schema keys are `BriefDescription`, `EventCode`, and `EventName`.

Validation should include JSON syntax checks, unique `EventName` checks, non-empty event-code checks, and POWER9 perf PMU event table generation. Metric expression validation is especially important for CPI and pipeline groups that reference these counters.
