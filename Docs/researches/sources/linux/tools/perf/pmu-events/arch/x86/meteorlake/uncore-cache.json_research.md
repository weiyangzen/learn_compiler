# Research: sources/linux/tools/perf/pmu-events/arch/x86/meteorlake/uncore-cache.json

## Purpose

This file defines Meteor Lake uncore cache-box events for perf. It focuses on HAC CBO table-of-requests allocation activity and gives users named aliases for observing queue allocation pressure and coherent data-read allocation traffic in the package-level cache/coherency fabric.

The file contains two events: `UNC_HAC_CBO_TOR_ALLOCATION.ALL` and `UNC_HAC_CBO_TOR_ALLOCATION.DRD`.

## Important APIs/Data Structures

The file is a JSON array of perf event objects. Important fields are:

- `EventName`: perf alias for the uncore event.
- `EventCode`: selector `0x35` for both entries.
- `UMask`: subevent qualifier, with `0x8` for all allocations and `0x1` for coherent data-read allocations.
- `Unit`: `HAC_CBO`, the uncore PMU namespace.
- `Counter`: `0,1`, indicating eligible counters in that uncore PMU.
- `PerPkg`: `1`, indicating package-scoped counting.
- `BriefDescription`: user-facing explanation.

Unlike the core pipeline files, there is no `SampleAfterValue`, because these are uncore counting events rather than sampled core events.

## Control Flow

There is no executable control flow. Perf's build tooling loads the two JSON objects, emits generated event-table entries, and later resolves the named aliases to uncore PMU encodings. At runtime, a user selecting one of these aliases causes perf to program the `HAC_CBO` uncore PMU at package scope.

## Dependencies

The definitions depend on perf's uncore PMU event schema, the Meteor Lake model mapping, and kernel support for the `HAC_CBO` unit. They also depend on the hardware meaning of the HAC CBO TOR allocation event and its two masks.

## Integration Points

Integration points include `perf list` for uncore-cache aliases, `perf stat` for package-level cache/coherency measurements, and any uncore metrics that compute cache fabric pressure from all TOR allocations versus data-read allocations.

## Risks

The small file size makes schema drift easy to miss: losing `PerPkg` would make package-scope semantics ambiguous, and a wrong `Unit` would make the aliases fail to resolve. The two events share an `EventCode`, so the `UMask` must be preserved exactly. Users can also misinterpret `ALL` because the description notes that retries are included.

## Test/Build Signals

Build validation should include JSON parsing and successful pmu-events generation. Runtime signals include `perf list` showing the `UNC_HAC_CBO_TOR_ALLOCATION.*` aliases under the Meteor Lake uncore cache group and `perf stat` accepting those aliases on a system exposing `HAC_CBO`.
