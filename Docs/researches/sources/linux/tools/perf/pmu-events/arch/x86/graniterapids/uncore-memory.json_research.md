# Research: sources/linux/tools/perf/pmu-events/arch/x86/graniterapids/uncore-memory.json

## Purpose

This file defines Granite Rapids integrated memory controller uncore events for perf. It is a JSON array of 94 descriptors for the `IMC` unit, covering DRAM command counts, CAS traffic by subchannel, memory clocks, refresh behavior, power-down/self-refresh residency, throttling, and read/write queue pressure.

The file lets perf expose memory-controller behavior with stable event aliases rather than requiring users to program raw IMC event codes and masks.

## Important APIs/Data Structures

Each entry is a perf PMU event descriptor. Important fields are:

- `EventName`: `UNC_M_*` alias, often grouped by command or queue family.
- `EventCode` and `UMask`: IMC hardware selector and subselector.
- `Counter`: always `0,1,2,3`, indicating all four programmable counters are allowed.
- `Unit`: always `IMC`.
- `PerPkg`: package-scoped uncore event marker.
- `BriefDescription`, occasional `PublicDescription`, and `Experimental`: user-facing documentation and maturity metadata.

Important event families include `UNC_M_ACT_COUNT`, `UNC_M_CAS_COUNT_SCH0`, `UNC_M_CAS_COUNT_SCH1`, `UNC_M_CLOCKTICKS`, `UNC_M_HCLOCKTICKS`, `UNC_M_PRE_COUNT`, `UNC_M_RPQ_*`, `UNC_M_WPQ_*`, `UNC_M_RDB_*`, `UNC_M_POWERDOWN_CYCLES`, `UNC_M_SELF_REFRESH`, and throttle or refresh-rate groups.

## Control Flow

The file is declarative. Perf's pmu-events build step parses the JSON and generates lookup data. At runtime, perf resolves an alias such as `UNC_M_CAS_COUNT_SCH0.RD` to its `EventCode`, `UMask`, `Unit`, counter list, and package scope before programming an IMC PMU counter.

The structure uses families with shared event codes and differentiated `UMask` values. For example, subchannel 0 CAS counts use event code `0x05`, while subchannel 1 uses `0x06`; read/write and underfill variants are selected by masks.

## Dependencies

The descriptors depend on perf's PMU JSON schema and Granite Rapids IMC uncore PMU support. Hardware behavior is required for interpreting DCLK/HCLK, subchannel, page policy, refresh, and queue occupancy events correctly.

Schema-wise, the file uses only common event fields plus `PerPkg`, `PublicDescription`, and `Experimental`, so it is less dependent on special filter fields than the IIO file.

## Integration Points

The `Unit: IMC` field connects these aliases to kernel-exposed memory-controller PMU instances. The generated event table supports `perf list` discovery and `perf stat` measurement for memory bandwidth, queue pressure, page policy, refresh overhead, power-down, self-refresh, and throttling investigations.

CAS and queue events are especially relevant to higher-level memory bandwidth or latency analysis because they can be combined with clockticks and occupancy events.

## Risks

Many entries are marked `Experimental`, particularly some activate, CAS write, refresh, and power/throttle details. Several descriptions are highly similar, so mask mistakes could create aliases that look right but measure the wrong subcase.

Subchannel and pseudo-channel naming requires care. Misinterpreting `SCH0`, `SCH1`, `PCH0`, and `PCH1` can lead to incorrect aggregation in scripts that consume perf event names.

## Test/Build Signals

The file is valid JSON and contains 94 descriptors for `IMC`. Build signals are successful pmu-events parsing and generated table compilation. Runtime signals on Granite Rapids include `perf list` showing `UNC_M_*` aliases and representative `perf stat` measurements for clockticks, CAS reads/writes, queue inserts, and throttling events.
