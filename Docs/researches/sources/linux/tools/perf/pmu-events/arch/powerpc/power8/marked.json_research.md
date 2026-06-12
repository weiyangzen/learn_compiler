# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power8/marked.json

## Purpose

This file defines 132 Power8 raw perf events for marked or sampled instruction behavior. It covers marked branch events, marked data-cache reload source and latency events, marked DERAT/DTLB misses, marked data page-table-entry source events, fabric response events, marked instruction lifecycle events, marked load/store behavior, marked unit finish events, and synchronous marked-event categories.

## Important APIs/Data Structures

The file is a JSON array of raw event objects with `EventCode`, `EventName`, `BriefDescription`, and `PublicDescription`. Most names start with `PM_MRK_`; the remaining entries include `PM_MULT_MRK` and `PM_SYNC_MRK_*`.

Important families include:

- Marked branch and instruction lifecycle: `PM_MRK_BR_CMPL`, `PM_MRK_BR_MPRED_CMPL`, `PM_MRK_INST_DISP`, `PM_MRK_INST_ISSUED`, `PM_MRK_INST_FIN`, `PM_MRK_INST_CMPL`, and `PM_MRK_INST_TIMEO`.
- Marked data reload source and cycles: paired events such as `PM_MRK_DATA_FROM_L2` and `PM_MRK_DATA_FROM_L2_CYC`, plus L3, L4, memory, local/remote/distant, on-chip/off-chip, and shared/modified variants.
- Marked translation: `PM_MRK_DERAT_MISS*`, `PM_MRK_DTLB_MISS*`, and `PM_MRK_DPTEG_FROM_*`.
- Marked fabric and store behavior: `PM_MRK_FAB_RSP_*`, `PM_MRK_ST_CMPL`, `PM_MRK_ST_FWD`, `PM_MRK_ST_NEST`, and store drain/complete cycle events.
- Synchronous categories: `PM_SYNC_MRK_*` events for branch link, mispredict, fixed-point divide, L2/L3 hit or miss, and probe nop cases.

## Control Flow

The file is declarative. Perf registers each marked-event alias and maps it to its PMU event code. The control-flow-like relationship is in the event lifecycle: marked instructions can be decoded, dispatched, issued, finished, completed, timed out, or attributed to unit-specific and memory-source outcomes. The JSON does not enforce that sequence; it only names the counters.

## Dependencies

The file depends on Power8 marked-event support, including marked instruction sampling semantics and event codes. It also depends on cache hierarchy, memory locality, TLB, and fabric response terminology shared with the unmarked Power8 cache, memory, and front-end event files.

## Integration Points

This file integrates sampled-instruction attribution into perf's Power8 event catalog. It is useful when users need latency and source information for sampled loads or marked instructions instead of aggregate-only counters. The `_CYC` variants provide cycle-duration views that complement count events, and the lifecycle events help diagnose where sampled instructions are lost or delayed.

## Risks

The event set is large and highly repetitive, which increases copy/paste risk. Count and cycle variants differ only by suffix in many cases, so consumers must not treat them interchangeably. The marked and synchronous marked prefixes also carry specific sampling semantics; mixing these with unmarked aggregate events would produce incorrect interpretations.

## Test/Build Signals

Validation should confirm that all 132 entries parse, have public descriptions, and generate aliases. Runtime checks should verify recognition of core marked lifecycle events such as `PM_MRK_INST_DISP`, `PM_MRK_INST_FIN`, `PM_MRK_INST_CMPL`, and at least one marked load miss/source event. Documentation checks should preserve `_CYC` descriptions as latency counters rather than count counters.
