# Research: sources/linux/tools/perf/pmu-events/arch/x86/grandridge/uncore-memory.json

## Purpose

This JSON file defines Grand Ridge memory-controller uncore PMU events for perf. It contains 80 package-scoped aliases for the `IMC` unit, covering activation/precharge counts, CAS counts by scheduler, read and write queue inserts, read data buffer occupancy, powerdown states, refresh-related cycles, and throttling cycles.

## Important APIs/Data Structures

The file is a top-level JSON array of event objects. Common fields are `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, `Unit`, `PerPkg`, and `Experimental`. All entries are assigned to `Unit: "IMC"` and counters `0,1,2,3` with `PerPkg: "1"`.

Important event families include `UNC_M_CAS_COUNT_SCH0` and `UNC_M_CAS_COUNT_SCH1` for read/write CAS classes, `UNC_M_RPQ_INSERTS` and `UNC_M_WPQ_INSERTS` for queue insertion pressure, `UNC_M_POWERDOWN_CYCLES` for low-power state residency, `UNC_M_PRE_COUNT` and `UNC_M_ACT_COUNT` for DRAM command activity, and throttle families for low, mid, high, and critical conditions.

## Control Flow

The file has no executable branches. Perf table generation reads each JSON object and produces an alias mapping from `EventName` to IMC PMU programming fields. At runtime, choosing an alias selects the IMC unit, event code, mask, and counter constraints. The suffix naming convention determines whether the alias counts a scheduler, read/write class, underfill condition, power state, or throttle threshold.

## Dependencies

The file depends on a Grand Ridge IMC uncore PMU with four programmable counters and package-level visibility. It also depends on perf's event-table parser accepting the common JSON fields and optional experimental markers. The semantics depend on Grand Ridge memory-controller command, queue, and power-state hardware matching the encoded `EventCode` and `UMask` values.

## Integration Points

These events integrate with perf as memory-controller aliases for Grand Ridge. They are the natural counterpart to CHA and B2CMI events that show requests reaching memory and to IIO events that may generate memory traffic. A complete memory-performance study can use the CAS count aliases for bandwidth-like signals, queue inserts or occupancy for pressure, and throttle or powerdown aliases for power-management effects.

## Risks

Forty-eight entries are marked `Experimental`, including many power and throttle signals. Scheduler-specific aliases such as `SCH0` and `SCH1` require care when aggregating memory channels or comparing systems. Counts are package-level and may represent controller-wide behavior rather than a single core or thread. Some names distinguish similar conditions such as regular read, underfill read, non-preemptive write, and preemptive write; incorrectly grouping them can hide important memory-controller behavior.

## Test/Build Signals

The source is valid JSON. Build checks should verify that all aliases carry `Unit: "IMC"`, package scope, and valid counter constraints. Runtime smoke tests should confirm that representative aliases such as `UNC_M_CLOCKTICKS`, `UNC_M_CAS_COUNT_SCH0.RD`, `UNC_M_RPQ_INSERTS.ALL`, and power or throttle cycle events appear in perf's Grand Ridge event list and can be programmed on supported hardware.
