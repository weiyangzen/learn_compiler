# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power10/others.json

## Purpose

This file defines 14 miscellaneous Power10 raw perf events that do not fit the larger pipeline, PMC, or translation categories. The events cover adjunct execution state, instruction dispatch, demand load miss reloads, instruction-cache reloads, synchronization completion, load/store port behavior, prefetch stream conflicts, and fetch blockage due to a full instruction buffer.

## Important APIs/Data Structures

The file is a JSON array of raw event objects. Every object has `EventCode`, `EventName`, and `BriefDescription`. There is no `PublicDescription`, `MetricExpr`, or grouping metadata.

Representative event names include `PM_ADJUNCT_CYC`, `PM_ADJUNCT_INST_CMPL`, `PM_INST_DISP`, `PM_LD_DEMAND_MISS_L1`, `PM_L1_ICACHE_RELOADED_ALL`, `PM_ISYNC_CMPL`, `PM_LD0_32B_FIN`, `PM_LD1_32B_FIN`, `PM_ST0_UNALIGNED_FIN`, `PM_ST1_UNALIGNED_FIN`, `PM_DC_PREF_STRIDED_CONF`, and `PM_NO_FETCH_IBUF_FULL_CYC`.

## Control Flow

The JSON itself has no control flow. Perf treats each object as an event alias: the `EventName` is exposed to users, the `EventCode` maps to the architecture-specific PMU encoding, and the description documents what the counter means. These events then become selectable raw counters and can also serve as dependencies for derived metrics in Power10 metric files.

## Dependencies

The entries depend on Power10 PMU support for each hexadecimal event code. Several codes are short forms such as `0x10066` and others are wider encodings such as `0x00000038BC`, so consumers must preserve the string form without normalizing away meaningful bits.

This file is a dependency provider for metrics that reference `PM_INST_DISP`, `PM_LD_DEMAND_MISS_L1`, and `PM_L1_ICACHE_RELOADED_ALL`.

## Integration Points

The file integrates into perf's Power10 event namespace as a catch-all category. It supports analysis that crosses functional boundaries: adjunct state accounting, dispatch volume, load-demand miss reload count, instruction-cache reload count, `isync` completion, unaligned load/store behavior, strided prefetch conflicts, and fetch stalls caused by instruction-buffer pressure.

## Risks

Because this is a small miscellaneous file, events here can be easy to overlook when building metrics or validating event coverage. The mix of event-code widths increases the risk of accidental formatting changes. Some descriptions are very specific to microarchitectural conditions, so incorrect categorization by tooling or documentation could mislead users even if the raw event encoding is correct.

## Test/Build Signals

Signals include successful JSON parsing, preservation of all event-code strings, and perf event alias generation for all 14 names. Metric-resolution tests should confirm that derived metrics referring to `PM_INST_DISP`, `PM_LD_DEMAND_MISS_L1`, or instruction-cache reload events can find these aliases.
