# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power8/other.json

## Purpose

This file defines a broad set of raw POWER8 PMU events that do not fit into the smaller specialized files in this directory. It is a flat perf event table: each record maps a symbolic event name to a hardware event selector and short descriptions.

The file contains 574 records. Its coverage is intentionally wide, including branch prediction, pump prediction, cache and memory-source behavior, LSU activity, instruction and data reload sources, transactional memory, thread and group completion state, vector/scalar unit activity, marked events, and several miscellaneous core events.

## Important APIs/data structures

Each array element follows the raw perf PMU event schema:

- `EventCode`: encoded POWER8 event selector as a hexadecimal string, for example `0x1f05e`, `0x610050`, or `0x40ac`.
- `EventName`: symbolic perf event name, always in the `PM_*` namespace.
- `BriefDescription`: concise explanation shown by perf tooling.
- `PublicDescription`: longer public-facing explanation when available; many records leave this empty.

The event-name families are the main practical data structure. Prominent prefixes include `PM_MRK`, `PM_INST`, `PM_DATA`, `PM_LSU`, `PM_BR`, `PM_L3`, `PM_GCT`, `PM_CMPLU`, `PM_ISU`, `PM_GRP`, `PM_IC`, `PM_DISP`, `PM_ALL`, `PM_DPTEG`, `PM_IPTEG`, `PM_TM`, and `PM_VSU0`/`PM_VSU1`.

## Control flow

There is no executable control flow. The control path is data-driven through perf:

1. perf selects the POWER8 PMU event table for the running target.
2. this file contributes raw event records to the generated event database.
3. users or derived metrics refer to events by `EventName`.
4. perf maps the selected name to `EventCode`, programs the PMU, and reports collected counts with the matching descriptions.

The file also supports derived metrics indirectly because `metrics.json` formulas reference many of these event names.

## Dependencies

The file depends on perf's POWER8 PMU event parser accepting the standard event fields and interpreting `EventCode` values for the POWER8 PMU. It also depends on the architectural validity of each event selector for POWER8.

Several event families are dependencies for metrics in `metrics.json`, especially branch prediction counters such as `PM_BR_BC_8`, `PM_BR_BC_8_CONV`, `PM_BR_MPRED_*`, and `PM_BR_PRED_*`; memory and cache source counters such as `PM_DATA_FROM_*`; translation counters such as `PM_DPTEG_*` and `PM_IPTEG_*`; and completion or GCT events such as `PM_GCT_*` and `PM_CMPLU_*`.

## Integration points

This file integrates into the Linux perf PMU events hierarchy at `tools/perf/pmu-events/arch/powerpc/power8`. It provides raw events for:

- direct `perf stat -e PM_*` and `perf record -e PM_*` use on POWER8 systems.
- `perf list` event discovery with brief and public descriptions.
- derived metric formulas in `metrics.json`.
- analysis workflows around branch behavior, cache hierarchy, data-source locality, transactional memory, vector unit utilization, and thread/group scheduling behavior.

Because it is a broad catch-all event list, it is likely one of the primary symbol sources used by the POWER8 metric file.

## Risks

The large size and broad scope increase the chance of duplicate, stale, or inconsistent descriptions. Some `PublicDescription` strings are empty, truncated, or worded differently from `BriefDescription`, which can reduce user clarity even when the event encoding is correct.

Hardware event encodings are opaque hex strings; a single incorrect digit would not be caught by JSON syntax validation. The file also includes events with similar names that differ by unit, source, or completion stage, so metric formulas can become semantically wrong if they reference a near-match event.

Events with SMT, marked-event, transactional memory, and source-locality semantics may be workload- or mode-sensitive. Users can misinterpret counts if descriptions do not explain those constraints fully.

## Test/build signals

Useful validation signals are:

- `jq` or equivalent JSON validation succeeds for the top-level array.
- perf PMU event generation accepts all `EventCode` and `EventName` records.
- duplicate-name checks pass within the POWER8 event set.
- selected direct events, especially branch, memory-source, LSU, transactional memory, and VSU events, appear in `perf list` on a POWER8-targeted build.
- derived metrics that reference events from this file resolve without missing-symbol errors.
