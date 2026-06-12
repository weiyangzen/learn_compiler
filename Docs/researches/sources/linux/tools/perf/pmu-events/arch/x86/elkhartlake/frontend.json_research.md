# Research: sources/linux/tools/perf/pmu-events/arch/x86/elkhartlake/frontend.json

## Purpose

This JSON file defines Elkhart Lake frontend PMU events for branch-address clears, decode restriction, and instruction-cache access behavior. It supports analysis of frontend delivery problems such as branch resteers, wrong predecode information, and instruction-cache misses.

The file contains nine event records.

## Important APIs/Data Structures

The file is a JSON array of event objects with `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and selected `PublicDescription` fields. All listed events are programmable on generic counters `0,1,2,3`.

The principal event families are `BACLEARS.*`, `DECODE_RESTRICTION.PREDECODE_WRONG`, and `ICACHE.*`. `BACLEARS` variants distinguish conditional, indirect, return, unconditional, and aggregate branch-address-clear conditions. `ICACHE.ACCESSES`, `ICACHE.HIT`, and `ICACHE.MISSES` expose instruction-cache lookup outcomes.

## Control Flow

During perf table generation, each frontend event record is converted into a symbolic event entry. At runtime, event selection maps a name such as `ICACHE.MISSES` or `BACLEARS.INDIRECT` to its event code and umask, then the x86 PMU programs a generic counter.

The file is purely declarative. The frontend classification is provided by event names and descriptions rather than code branches.

## Dependencies

This file depends on Elkhart Lake frontend PMU semantics for BACLEAR and instruction-cache events. It also depends on perf's common event fields and the generic counter capacity declared in `counter.json`.

The events complement topdown frontend-bound events in `pipeline.json`, especially `TOPDOWN_FE_BOUND.*`, but no direct formula dependency is encoded in this file.

## Integration Points

The records integrate with `perf list`, `perf stat -e`, and user workflows that drill down after seeing frontend-bound stalls. `ICACHE.MISSES` also integrates conceptually with cache and virtual-memory events, since instruction-cache misses can overlap with ITLB walks and memory-bound instruction fetch stalls.

Metrics or scripts may combine `BACLEARS.*` with branch retired and misprediction events from `pipeline.json` to diagnose branch prediction quality.

## Risks

Frontend event names are easy to confuse with retired branch misprediction events. `BACLEARS.*` counts branch-address-clear mechanisms, not necessarily retired bad branches, so documentation and report consumers must not treat it as a direct misprediction rate.

Instruction-cache hit and access events require consistent interpretation of access granularity. If future tooling groups events by file name, moving these records could alter discoverability even if encodings remain unchanged.

## Test/Build Signals

The file should parse as a nine-record JSON array. Build validation is successful pmu-events generation. Runtime checks include `perf stat -e ICACHE.ACCESSES,ICACHE.MISSES,BACLEARS.ANY` on matching hardware and verifying the events appear under `perf list`.
