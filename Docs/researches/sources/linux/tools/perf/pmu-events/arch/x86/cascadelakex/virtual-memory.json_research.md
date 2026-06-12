# Research: sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/virtual-memory.json

## Purpose

`virtual-memory.json` defines 28 Cascade Lake Xeon core PMU aliases for TLB misses, page walks, extended page-table walk activity, and TLB flushes. It lets perf users observe instruction, load, and store address-translation behavior without manually programming raw event selectors.

## Important APIs/data structures

The file is a JSON array of event objects. Observed fields are `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`. All entries use general counters `0,1,2,3`; no `Unit` field is declared, so these are core PMU events selected by the Cascade Lake Xeon model rather than uncore-box events.

Event families are balanced across `DTLB_LOAD_MISSES` (8 entries), `DTLB_STORE_MISSES` (8), and `ITLB_MISSES` (8), with additional `EPT.WALK_PENDING`, `ITLB.ITLB_FLUSH`, `TLB_FLUSH.DTLB_THREAD`, and `TLB_FLUSH.STLB_ANY` records. The load/store/instruction families include page-walk causes, STLB hits, walk-active cycles, completed walks, page-size-specific completed walks, and walk-pending activity.

## Control flow

The file is data-only. Perf parses it during event table generation, associates the objects with the Cascade Lake Xeon model, and later resolves aliases from command-line event names to event code, umask, counter mask, and sampling metadata. The apparent branching is encoded in naming and masks: separate objects distinguish load, store, instruction, EPT, and flush cases.

## Dependencies

This file depends on perf's core PMU event schema, the Cascade Lake Xeon CPU model map, and the hardware definitions for DTLB, ITLB, STLB, page-miss handler, EPT walk, and TLB flush events. `CounterMask` on walk-active records depends on perf correctly applying threshold-style counter constraints, and `SampleAfterValue` depends on perf's sampling/event default handling.

## Integration points

Event names become selectors for `perf list`, `perf stat`, and sampling commands. The aliases integrate with sibling Cascade Lake Xeon files as the virtual-memory category of the same model-specific PMU table. Descriptions and sample-after defaults influence user-facing documentation and default sampling behavior for translation-related events.

## Risks

Several events have similar names but different semantics, such as `WALK_ACTIVE`, `WALK_PENDING`, and `WALK_COMPLETED`; confusing these can lead to incorrect analysis. Page-size-specific aliases rely on correct `UMask` encodings, and copy errors would be hard to catch by JSON validation alone. EPT walk descriptions are virtualization-specific, so counts may be absent or misleading outside virtualized workloads. Counter constraints can affect whether combinations schedule together.

## Test/build signals

The file should parse cleanly as a 28-object JSON array. Schema validation should confirm the expected `DTLB_LOAD_MISSES`, `DTLB_STORE_MISSES`, `ITLB_MISSES`, `EPT`, `ITLB`, and `TLB_FLUSH` families remain present. Perf build validation should generate x86 event tables successfully. Runtime smoke tests on matching hardware should verify `perf list` and `perf stat -e` accept representative aliases such as `DTLB_LOAD_MISSES.WALK_COMPLETED`, `ITLB_MISSES.STLB_HIT`, and `TLB_FLUSH.STLB_ANY`.
