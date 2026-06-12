# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen3/memory.json

## Purpose

This file defines Zen 3 load/store and memory-system PMU events for perf. It includes load/store dispatch, memory ordering and lock events, data-cache accesses and fills, software and hardware prefetch fills, L1 DTLB misses, table-walker activity, TLB flushes, and not-halted cycles.

## Important APIs/Data Structures

The data is a JSON array of event descriptors. Fields include `EventName`, `EventCode`, `UMask`, `BriefDescription`, and sometimes `PublicDescription`. Important families include `ls_dispatch.*`, `ls_locks.*`, `ls_dc_accesses`, `ls_dmnd_fills_from_sys.*`, `ls_any_fills_from_sys.*`, `ls_hw_pf_dc_fills.*`, `ls_sw_pf_dc_fills.*`, `ls_l1_d_tlb_miss.*`, `ls_tablewalker.*`, `ls_tlb_flush`, and `ls_not_halted_cyc`.

## Control Flow

The JSON has no executable control flow. Perf's generator reads each event object, builds event alias tables, and lets perf users select these events by name. During collection, the kernel PMU driver programs the event code and mask for the selected load/store or memory event.

## Dependencies

The descriptors depend on Zen 3 load/store PMU encodings and perf's x86 pmu-events schema. Recommended metrics reference several of these names for L1 data-cache fills, TLB miss metrics, macro-op dispatch context, and cycle denominators.

## Integration Points

This file integrates with perf's core PMU event map and feeds Zen 3 recommended metrics. It provides the memory-side inputs needed to connect cache-fill source, DTLB behavior, prefetch effectiveness, lock behavior, and load/store dispatch activity.

## Risks

Many event names differ only by fill source, page size, prefetch source, or dispatch type. Incorrect masks can turn a demand-fill metric into an all-fill or prefetch metric. Some events count speculative or implementation-specific load/store activity, so user-facing descriptions should not imply exact architectural memory operations.

## Test/Build Signals

Signals include valid JSON, successful perf event generation, `perf list` output for the `ls_*` names, and runtime checks using memory bandwidth, TLB stress, locked operations, and prefetch-heavy workloads on Zen 3 hardware.
