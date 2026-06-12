# Research: sources/linux/tools/perf/pmu-events/arch/x86/sierraforest/uncore-memory.json

## Purpose

This JSON file defines Sierra Forest integrated memory-controller uncore PMU aliases for perf. It contains 90 package-scoped `IMC` events covering DRAM activate and precharge commands, CAS counts for two schedulers, read and write queue inserts and occupancy, read data buffer inserts and occupancy, clockticks, refresh and powerdown residency, and memory power or throttle conditions.

## Important APIs/Data Structures

The file is a JSON array of event objects. Common fields are `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PerPkg`, `Unit`, and usually `UMask`; selected entries include `PublicDescription` or `Experimental`.

All entries use `Unit: "IMC"`, `PerPkg: "1"`, and counters `0,1,2,3`. Important families include `UNC_M_ACT_COUNT`, `UNC_M_PRE_COUNT`, `UNC_M_CAS_COUNT_SCH0`, `UNC_M_CAS_COUNT_SCH1`, `UNC_M_RPQ_INSERTS`, `UNC_M_WPQ_INSERTS`, `UNC_M_RDB_INSERTS`, `UNC_M_POWERDOWN_CYCLES`, `UNC_M_MR4_2XREF_CYCLES`, `UNC_M_PDC_MR4ACTIVE_CYCLES`, and throttle families for low, mid, high, and critical conditions.

## Control Flow

The file is declarative data. Perf's event-table generator reads the JSON and emits aliases that map the visible event names to IMC PMU encodings. At runtime, selecting an alias programs the memory-controller unit with the listed event code, unit mask, package scope, and counter constraints.

Event-name suffixes encode the main selection dimensions: scheduler `SCH0` or `SCH1`, pseudo-channel `PCH0` or `PCH1`, read/write class, regular versus underfill reads, preemptive versus non-preemptive writes, DIMM or rank selection, and throttle slot.

## Dependencies

The table depends on Sierra Forest IMC hardware and perf support for package-scoped uncore PMUs. It also depends on the common pmu-events JSON schema for event aliases, masks, counters, descriptions, and experimental markers. The power, throttle, and scheduler-specific events rely on hardware semantics matching the encoded `EventCode` and `UMask` values.

## Integration Points

These aliases are the memory-controller side of Sierra Forest perf analysis. CAS count events can be used as bandwidth-oriented signals, queue insert and occupancy events expose controller pressure, and throttle or powerdown events explain performance changes caused by memory power management. They integrate naturally with IIO events for DMA or PCIe-driven traffic and with core virtual-memory events when page walk behavior affects memory activity.

## Risks

Fifty entries are marked `Experimental`, including many power and throttle events. Scheduler, pseudo-channel, DIMM, rank, and slot suffixes must be preserved exactly because aggregation mistakes can hide imbalance or misattribute pressure. Several families distinguish similar conditions such as regular reads, underfill reads, preemptive writes, non-preemptive writes, and page-hit or page-miss precharges; broad grouping can produce misleading summaries.

## Test/Build Signals

The file parses as valid JSON and contains 90 entries. Build checks should confirm every entry is package-scoped and uses `Unit: "IMC"`. Runtime validation on Sierra Forest should verify `perf list` exposes aliases such as `UNC_M_CLOCKTICKS`, `UNC_M_CAS_COUNT_SCH0.RD`, `UNC_M_RPQ_INSERTS.SCH0_PCH0`, `UNC_M_WPQ_OCCUPANCY_SCH1_PCH1`, and representative power or throttle cycle events.
