# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwell/frontend.json

## Purpose

This JSON file defines 28 Broadwell frontend PMU events for perf. It covers branch resteers, DSB-to-MITE switch penalties, instruction-cache hit/miss/stall behavior, Instruction Decode Queue delivery from DSB, MITE, and Microcode Sequencer paths, and frontend under-delivery to the Resource Allocation Table.

## Important APIs/Data Structures

The file is a top-level array of event records. Common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and optional `PublicDescription`, `CounterMask`, `EdgeDetect`, and `Invert`.

The main families are `IDQ.*` with 17 entries, `IDQ_UOPS_NOT_DELIVERED.*` with 6 entries, `ICACHE.*` with 3 entries, plus `BACLEARS.ANY` and `DSB2MITE_SWITCHES.PENALTY_CYCLES`. `IDQ` events classify uop delivery by source path and Microcode Sequencer state. `IDQ_UOPS_NOT_DELIVERED` events encode frontend under-supply when backend conditions allow delivery.

## Control Flow

There is no procedural control flow. Perf loads the definitions and programs Broadwell counters based on the event selectors, masks, and qualifiers.

The diagnostic flow starts from broad frontend symptoms and narrows to sources. `IDQ_UOPS_NOT_DELIVERED.CORE` supports a top-level frontend-bound metric. `IDQ_UOPS_NOT_DELIVERED.CYCLES_0_UOPS_DELIV.CORE` supports fetch latency diagnosis. `IDQ.DSB_*`, `IDQ.MITE_*`, and `IDQ.MS_*` then distinguish decoded-uop-cache, legacy decode, and microcode delivery paths. `ICACHE.*`, `BACLEARS.ANY`, and `DSB2MITE_SWITCHES.PENALTY_CYCLES` explain common sources of frontend delay.

## Dependencies

The file depends on Broadwell PMU semantics for event codes `0xe6`, `0xAB`, `0x80`, `0x79`, and `0x9C`. The events use generic core counters `0,1,2,3`, with some entries adding `CounterMask`, `EdgeDetect`, or `Invert` qualifiers.

`bdw-metrics.json` depends heavily on these frontend events. Examples include `tma_frontend_bound` from `IDQ_UOPS_NOT_DELIVERED.CORE`, `tma_fetch_latency` from `IDQ_UOPS_NOT_DELIVERED.CYCLES_0_UOPS_DELIV.CORE`, `tma_dsb` from `IDQ.ALL_DSB_CYCLES_*`, `tma_mite` from `IDQ.ALL_MITE_CYCLES_*`, `tma_ms_switches` from `IDQ.MS_SWITCHES`, `tma_icache_misses` from `ICACHE.*`, and branch-resteer metrics from `BACLEARS.ANY` and related branch events.

## Integration Points

Perf exposes these event names for direct counting and also uses them as base symbols for top-down frontend metrics. They integrate with the Broadwell metric hierarchy under frontend-bound, fetch-latency, fetch-bandwidth, DSB, MITE, Microcode Sequencer, branch-resteer, and instruction-cache categories.

The file also integrates with compiler and code layout analysis. DSB versus MITE delivery can reveal instruction-cache and decoded-uop-cache behavior; branch resteers and BACLEARS can reveal branch prediction and indirect branch issues; Microcode Sequencer events can expose complex instruction expansion; and under-delivery events help separate frontend stalls from backend stalls.

## Risks

Several events rely on `CounterMask`, `EdgeDetect`, or `Invert`, so dropping a qualifier during conversion would change the event's meaning. `IDQ_UOPS_NOT_DELIVERED` semantics also exclude periods where the backend is stalled, so interpreting them as total missing uops without that condition would overstate frontend responsibility.

Frontend source categories can overlap or interact. For example, a DSB miss can lead to MITE delivery and a DSB-to-MITE penalty, while branch resteers can produce fetch latency that also appears in under-delivery metrics. Reports or metrics that sum these categories naively may double count.

The terminology is Broadwell-specific and tied to Intel frontend internals such as DSB, MITE, IDQ, RAT, and Microcode Sequencer. Porting names or formulas to another microarchitecture without matching event semantics is risky.

## Test/Build Signals

Basic validation is JSON parseability and the presence of 28 event objects. Build validation should confirm generated perf tables include representative names from each family: `BACLEARS.ANY`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`, `ICACHE.MISSES`, `IDQ.DSB_UOPS`, and `IDQ_UOPS_NOT_DELIVERED.CORE`.

Runtime validation should include direct `perf stat` checks for instruction-cache and IDQ events, plus metric checks for `tma_frontend_bound`, `tma_fetch_latency`, `tma_dsb`, `tma_mite`, and `tma_ms_switches`. Failure signals include event qualifier loss, missing symbols in metric formulas, or scheduling errors when several frontend events are grouped.
