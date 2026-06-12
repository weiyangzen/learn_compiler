# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellde/virtual-memory.json

## Purpose

`virtual-memory.json` defines 38 Broadwell-DE core PMU events related to virtual memory translation behavior. The table covers DTLB load misses, DTLB store misses, ITLB misses and flushes, extended page table walk cycles, page-walker loads, and TLB flush activity. Unlike the uncore files in this group, these events are core PMU aliases and do not carry a `Unit` or `PerPkg` field.

## Important APIs/Data Structures

The file is a JSON array of perf event objects using these fields:

- `EventName`: perf alias, including families `DTLB_LOAD_MISSES`, `DTLB_STORE_MISSES`, `ITLB_MISSES`, `EPT`, `ITLB`, `PAGE_WALKER_LOADS`, and `TLB_FLUSH`.
- `EventCode`: architectural or model-specific event select value.
- `UMask`: subevent mask for page size, miss type, STLB hit, walk duration, or flush type.
- `Counter`: allowed programmable counters, consistently `0,1,2,3`.
- `SampleAfterValue`: suggested sampling period used by perf event metadata.
- `Errata`: present on several page-walk-related aliases with value `BDM69`.
- `BriefDescription` and optional `PublicDescription`: user-facing descriptions.

The largest repeated groups are `DTLB_LOAD_MISSES`, `DTLB_STORE_MISSES`, and `ITLB_MISSES`, each with miss-causes-walk, STLB-hit, walk-completed, page-size-specific walk-completed, and walk-duration variants. `PAGE_WALKER_LOADS` contributes seven aliases, while `EPT.WALK_CYCLES`, `ITLB.ITLB_FLUSH`, and `TLB_FLUSH.*` cover specialized translation events.

## Control Flow

There is no executable control flow. The data path is:

1. Perf's Broadwell-DE event table generator reads the JSON objects.
2. Aliases are generated with event code, umask, counter, sampling-period, and errata metadata.
3. Perf exposes those aliases to users and programs the core PMU when selected.
4. Sampling workflows may use `SampleAfterValue` as event metadata, while documentation/listing can surface errata and descriptions.

The structure relies on repeated event codes with different masks. For example, load DTLB miss events use `EventCode` `0x08`, store DTLB miss events use `0x49`, and ITLB miss events use `0x85`, while masks distinguish STLB hits, completed walks by page size, and walk duration.

## Dependencies

This file depends on perf's PMU events schema and Broadwell-DE core PMU event definitions. It also depends on perf support for carrying `Errata` and `SampleAfterValue` metadata through generated tables. The errata tag `BDM69` is a hardware-documentation dependency that affects trust and interpretation of several page-walk counters.

## Integration Points

The file integrates with the `tools/perf/pmu-events` generated event database for the Broadwell-DE x86 model. Users interact with these aliases through perf event names rather than raw event-select/umask pairs. The absence of `Unit` and `PerPkg` distinguishes this file from uncore event definitions and implies normal core PMU handling. `SampleAfterValue` influences default sampling behavior, and `Errata` annotations inform users and downstream documentation about known hardware caveats.

## Risks

The main risk is semantic confusion between closely related aliases: miss-causes-walk, walk-completed, page-size-specific walk-completed, STLB-hit, and walk-duration variants measure different parts of translation behavior. Several entries carry `Errata: BDM69`, so users should not treat affected counts as fully reliable without considering that hardware erratum. Copy/paste description issues are visible in the source, such as ITLB descriptions mentioning DTLB/store terminology, which can mislead users even when event code and mask data are correct. Because this file lacks `Unit`, accidentally treating it as uncore data would be wrong.

## Test/Build Signals

Basic validation should parse the file as JSON and confirm the 38-object array. The observed field set is `BriefDescription`, `Counter`, `Errata`, `EventCode`, `EventName`, `PublicDescription`, `SampleAfterValue`, and `UMask`. Group counts in the inspected source are 9 `DTLB_LOAD_MISSES`, 9 `DTLB_STORE_MISSES`, 9 `ITLB_MISSES`, 7 `PAGE_WALKER_LOADS`, 2 `TLB_FLUSH`, 1 `EPT`, and 1 `ITLB` alias. Build confidence comes from successful perf PMU event generation, and runtime confidence comes from `perf list`/event selection on Broadwell-DE or model-aware tests that include sampling metadata and errata display.
