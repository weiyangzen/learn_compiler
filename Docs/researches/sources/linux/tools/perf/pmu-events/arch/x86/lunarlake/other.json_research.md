# Research: sources/linux/tools/perf/pmu-events/arch/x86/lunarlake/other.json

## Purpose

This file defines miscellaneous Lunar Lake PMU events that do not fit the more specific cache, pipeline, memory, or TLB group files. It covers hardware assists, page faults, bus locks, L2 prefetch throttling, offcore response request filters, XQ full cycles, and prefetch-to-demand promotion events.

The data lets `perf` expose named events for both Lunar Lake core PMUs (`cpu_core`) and atom PMUs (`cpu_atom`) on hybrid systems. Users can select names such as `ASSISTS.HARDWARE`, `BUS_LOCK.SPLIT_LOCKS`, or `XQ.FULL` instead of programming raw event codes directly.

## Important APIs/data structures

The file is a JSON array of 21 event objects. Each event object follows the perf PMU event schema with fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`. Some offcore response events also include `MSRIndex` and `MSRValue`, which are required to program the associated offcore response filter MSRs.

Important event families include `ASSISTS.HARDWARE` and `ASSISTS.PAGE_FAULT` on `cpu_core`; `BUS_LOCK.BLOCKED_CYCLES`, `BUS_LOCK.LOCK_CYCLES`, `BUS_LOCK.NON_SPLIT_LOCKS`, and `BUS_LOCK.SPLIT_LOCKS` on `cpu_atom`; `DYNAMIC_PREFETCH_THROTTLER.LEVEL0_SOC` through `LEVEL4_SOC`; `OCR.*.ANY_RESPONSE` events for streaming write and all-request response filters; `XQ.FULL` on `cpu_core`; and `XQ_PROMOTION.*` on `cpu_atom`.

## Control flow

There is no executable control flow in the JSON. Perf's event processing flow reads each object, validates the event description fields, emits generated event tables, and later uses `Unit` to route the event to the appropriate PMU. If a user requests an offcore response event, the `MSRIndex` and `MSRValue` fields become part of the programming recipe in addition to the normal event code and unit mask.

The file has paired naming in one case: `OCR.STREAMING_WR.ANY_RESPONSE` appears for both `cpu_atom` and `cpu_core`, but with different event code encoding. Consumers must preserve `Unit` when resolving duplicate names.

## Dependencies

The file depends on the perf PMU JSON event schema and on Linux perf support for Intel hybrid PMU units named `cpu_core` and `cpu_atom`. It also depends on offcore response programming support for `MSRIndex` values `0x1a6,0x1a7` where those fields appear.

The event meanings depend on Lunar Lake PMU definitions: raw `EventCode`, `UMask`, `CounterMask`, and `MSRValue` values are hardware contract data. They should not be normalized across core and atom units without checking the hardware documentation.

## Integration points

These events integrate into the generated perf event tables for `arch/x86/lunarlake`. They are user-facing through `perf list`, `perf stat -e`, and similar command paths. They also provide source events for higher-level metrics, especially for assists, locks, prefetch throttling, and uncore request pressure.

The offcore response events integrate with perf's MSR programming path. The duplicate `OCR.STREAMING_WR.ANY_RESPONSE` entries require the event resolver to distinguish events by PMU unit on hybrid systems.

## Risks

The main risk is incorrect unit routing. Several event names exist only for atom or core PMUs, and one OCR name exists for both with different encodings. If a consumer collapses names without considering `Unit`, it may program the wrong event.

Offcore response events carry additional risk because `MSRValue` controls a filter beyond `EventCode` and `UMask`; a mistyped filter can count a different request class while still parsing correctly. The broad `Counter` lists also assume the hardware and perf scheduler agree about allowed counters. Description-only entries such as `ASSISTS.PAGE_FAULT` have less public detail, which can reduce user confidence.

## Test/build signals

Useful signals include successful JSON parsing, successful perf PMU event generation, and `perf list` showing all 21 events under the Lunar Lake PMUs. Hardware-facing validation would use `perf stat -e cpu_core/.../` or `cpu_atom/.../` style selections on a Lunar Lake system and check that duplicate names resolve to the requested PMU.

For this work item, `jq` parsed the array and reported 21 event objects.
