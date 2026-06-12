# Research: sources/linux/tools/perf/pmu-events/arch/x86/grandridge/uncore-interconnect.json

## Purpose

This JSON file defines Grand Ridge uncore interconnect PMU events for perf. It covers 29 package-scoped aliases across the `B2CMI`, `IRP`, and `UBOX` units. The events describe mesh-to-memory interface activity, inbound request pipeline behavior, snoop responses, and a UBOX message event.

## Important APIs/Data Structures

The file is a top-level JSON array of event objects. Common fields include `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, `Unit`, `PerPkg`, and `Experimental`. `B2CMI` entries include clockticks, direct-to-core handling, IMC read/write request classes, prefetch CAM inserts/occupancy, tracker inserts/occupancy, and write-tracker inserts. `IRP` entries include clockticks, FAF inserts/occupancy, miscellaneous timeout/forwarding conditions, snoop response classes, and transaction count. The single `UBOX` entry is `UNC_U_EVENT_MSG.MSI_RCVD`.

All entries declare `PerPkg: "1"` and counters `0,1,2,3`, which makes the table a package-level uncore counter contract with four programmable counters per unit.

## Control Flow

The file has declarative data flow rather than executable control flow. Perf event tooling reads each object and converts the alias into hardware selector fields. At runtime, alias selection controls which uncore unit is opened and which event code and unit mask are programmed. The suffixes after the dot select sub-events such as `IMC_READS.NORMAL`, `IMC_WRITES.PARTIAL`, `SNOOP_RESP.ALL_HIT_M`, or `MISC0.FAST_REJ`.

## Dependencies

The table depends on the Grand Ridge uncore PMU units named by `Unit`: `B2CMI`, `IRP`, and `UBOX`. It also depends on perf's x86 JSON event parser supporting package-scoped uncore events and optional `Experimental` markers. No external includes or formulas appear in the file; each alias is self-contained in its object.

## Integration Points

This file integrates with other Grand Ridge perf event files as the interconnect-facing layer. `B2CMI` events connect memory-controller traffic to the mesh, `IRP` events describe inbound request and snoop behavior, and `UBOX` records a platform message signal. These aliases are useful when combined with cache, memory, and I/O event tables from the same architecture directory to separate cache-home-agent pressure from interconnect and memory-interface pressure.

## Risks

Fourteen of the 29 entries are marked `Experimental`, including several occupancy and miscellaneous conditions. Channel naming is narrow in some aliases, for example `CH0` variants, so users may need to verify whether an alias counts one channel, all channels, or a logical aggregate. The table mixes units with different hardware roles, so treating all entries as one uniform interconnect counter group can hide unit-specific semantics.

## Test/Build Signals

The source parses as valid JSON. Build validation should confirm that every object has an `EventName`, `EventCode`, `Counter`, `Unit`, and package scope, and that optional `UMask` values are accepted where present. Runtime smoke tests should show `UNC_B2CMI_*`, `UNC_I_*`, and `UNC_U_EVENT_MSG.MSI_RCVD` in perf's event list on supported Grand Ridge systems and should reject them gracefully on unsupported systems.
