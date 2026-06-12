# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen4/cache.json

## Purpose

This file defines Zen 4 cache and cache-adjacent PMU events for perf. It includes L1 data-cache fill sources, MAB allocations, prefetch activity, L2 request and cache request statistics, L2 prefetch hit/miss outcomes, instruction-cache and op-cache events, L3 lookup state, and sampled L3 fabric latency events.

## Important APIs/Data Structures

The file is a JSON array of event descriptors. Common fields include `EventName`, `EventCode`, `UMask`, `BriefDescription`, and optional L3-specific fields such as `Unit: L3PMC`, `SliceId`, `EnAllSlices`, `EnAllCores`, and `ThreadMask`. Major families include `ls_dmnd_fills_from_sys.*`, `ls_any_fills_from_sys.*`, `ls_hw_pf_dc_fills.*`, `ls_sw_pf_dc_fills.*`, `l2_request_g1.*`, `l2_cache_req_stat.*`, `l2_pf_*`, `l3_lookup_state.*`, and `l3_xi_sampled_latency*`.

## Control Flow

The file is declarative. Perf's generator reads these entries and builds aliases. At runtime, perf maps selected names to raw encodings and chooses either core PMU or L3 PMU programming depending on the descriptor fields.

## Dependencies

The descriptors depend on Zen 4 cache and L3 PMU encodings. Recommended Zen 4 metrics reference many of these events for L1 fill sources, L2 accesses, L2 misses, L3 access/miss/latency metrics, and instruction/op-cache miss ratios.

## Integration Points

This file is a primary dependency for Zen 4 cache analysis in perf. It connects low-level cache events to user-facing recommended metrics and to hardware-specific L3 PMC configuration options.

## Risks

The schema includes a misspelled key, `BriefDescript6ion`, in at least one entry, which can hide a description if tooling only recognizes `BriefDescription`. L3 events require correct slice/core/thread scope fields. Many fill-source masks are close variants, so mask drift can corrupt derived cache-source metrics.

## Test/Build Signals

Signals include JSON validation, generated pmu-events tables, `perf list` showing core and L3 cache events, successful scheduling of `L3PMC` aliases, and cache microbenchmarks showing expected movement in L1, L2, prefetch, and L3 latency counters.
