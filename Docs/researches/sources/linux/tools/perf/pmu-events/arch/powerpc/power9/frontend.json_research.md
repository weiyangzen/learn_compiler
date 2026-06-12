# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power9/frontend.json

## Purpose

This file defines 71 POWER9 PMU event descriptors grouped under the frontend category. The contents cover instruction-side translation and fetch behavior, pump prediction events, threshold state, dispatch and completion stalls, marked fabric responses, memory reload sources, branch completion, and several load/store queue conditions.

## Important APIs/Data Structures

The file is a top-level JSON array of objects with `EventCode`, `EventName`, and `BriefDescription`.

Key event families include `PM_IPTEG_FROM_*` for instruction-side PTE loads into the TLB, `PM_INST_*` for instruction fetch pump prediction and cache reload source behavior, `PM_CMPLU_STALL_*` for completion stalls, `PM_MRK_*` for marked or sampled events, and `PM_THRESH_*` for threshold counter state. It also includes direct counters such as `PM_LD_MISS_L1`, `PM_VECTOR_ST_CMPL`, `PM_IOPS_CMPL`, and `PM_BR_TAKEN_CMPL`.

The event descriptor schema is the main data structure. The `EventName` field is the integration contract for perf users and metric expressions.

## Control Flow

The file is declarative. A consumer parses the JSON array and registers each event in the POWER9 event table. Lookup is then by event name, followed by PMU programming with the associated hexadecimal `EventCode`.

Conceptually, frontend analysis can start from instruction-side events, then correlate with stall or marked events, but that workflow is external to this file. The JSON records themselves have no ordering requirements.

## Dependencies

The file depends on the standard POWER9 perf event descriptor schema and on hardware definitions for instruction-side PTEG sources, pump prediction scopes, queue fullness, and marked fabric response states.

Some event names overlap semantically with memory, pipeline, and marked groups. Derived metrics in `metrics.json` may depend on these symbolic names resolving exactly, especially stall and branch events.

## Integration Points

This file integrates with the POWER9 perf event catalog. It supports direct event selection and metric expressions that need instruction fetch, frontend stall, branch, and translation inputs.

The file is also an integration point between frontend and memory analysis: events such as `PM_INST_SYS_PUMP_MPRED`, `PM_INST_FROM_L3MISS`, and `PM_IPTEG_FROM_L3_NO_CONFLICT` explain instruction supply behavior, while data reload and marked-fabric entries connect frontend grouping to broader memory-system diagnostics.

## Risks

The file contains a broad mix of frontend, data reload, marked, LSU, and completion-stall counters. This could confuse users if tooling presents the file category as a strict subsystem boundary.

Several events describe cycle durations or marked-request behavior rather than simple event counts. Mislabeling those counters in derived documentation or metrics could lead to incorrect performance interpretations.

The close naming of events such as `PM_INST_SYS_PUMP_MPRED`, `PM_INST_SYS_PUMP_MPRED_RTY`, `PM_INST_PUMP_MPRED`, and `PM_INST_SYS_PUMP_CPRED` makes duplicate and typo checks important.

## Test/Build Signals

`jq` parsing succeeds for this source file, and the file contains 71 event records. The discovered schema keys are `BriefDescription`, `EventCode`, and `EventName`.

Validation should include JSON syntax checks, event-name uniqueness, non-empty event codes, and perf PMU event table generation. Metric build validation is especially relevant because branch, stall, and instruction-source metrics can refer to event names from this file.
