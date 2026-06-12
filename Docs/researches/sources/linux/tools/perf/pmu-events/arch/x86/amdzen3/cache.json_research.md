# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen3/cache.json

## Purpose

This JSON file defines Zen 3 cache, instruction-fetch, TLB, op-cache, L2, and L3 PMU events for perf's AMD x86 event database. It gives users named events for cache hierarchy behavior, including L2 request breakdowns, L2/L3 lookup states, instruction-cache fills, op-cache hit/miss states, and L3 PMC events.

## Important APIs/Data Structures

The file is a JSON array of event descriptor objects. The primary fields are `EventName`, `EventCode`, `UMask`, `BriefDescription`, and optional `Unit`. `Unit: L3PMC` marks events that are programmed through the L3 PMU rather than a core PMU counter. Event families include `l2_request_g1`, `l2_request_g2`, `l2_cache_req_stat`, `l3_lookup_state`, `l3_comb_clstr_state`, `ic_tag_hit_miss`, `op_cache_hit_miss`, and ITLB miss events.

## Control Flow

There is no executable control flow in the JSON itself. Perf's PMU event tooling reads the array, validates the fields, converts each descriptor into generated event tables, and exposes the event names to `perf list` and `perf stat`. At runtime, selecting one of these names maps to the encoded event code, mask, and PMU unit.

## Dependencies

The descriptors depend on the pmu-events JSON schema used by perf, AMD Zen 3 hardware event encodings, and perf support for regular core PMCs plus L3 PMCs. Recommended metrics can reference these event names for cache and TLB derived values.

## Integration Points

The file integrates with perf's architecture-specific x86 PMU event map for AMD Zen 3. It supplies raw event metadata used by generated lookup tables and by metric files such as Zen 3 recommended metrics that calculate cache access, miss, hit, and latency ratios.

## Risks

Incorrect `UMask` values would silently count the wrong subevent. Events sharing a common `EventCode` rely on distinct masks, so aggregation masks such as `.all` or `.all_no_prefetch` must remain consistent with the component masks. L3PMC events also require correct PMU unit tagging or perf may try to schedule them on the wrong counter type.

## Test/Build Signals

Useful signals include successful JSON parsing, successful perf pmu-events table generation, `perf list` showing the Zen 3 cache event names, and `perf stat` accepting representative core and `L3PMC` events on matching Zen 3 hardware.
