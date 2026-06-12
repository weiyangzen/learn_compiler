# Research: sources/linux/tools/perf/pmu-events/arch/x86/meteorlake/other.json

## Purpose

This file defines miscellaneous raw PMU events for Meteor Lake that do not fit one of the more specific event category files. It contains eight event objects covering hardware assists, page faults, LBR inserts, streaming write offcore responses, and cycles when the uncore request queue cannot accept more work.

The entries are split evenly between Meteor Lake PMU unit classes: four `cpu_core` events and four `cpu_atom` events. Several of these events are direct dependencies for higher-level metrics in `mtl-metrics.json`, especially assists, page-fault, streaming-store, and uncore/backpressure metrics.

## Important APIs/data structures

The top-level data structure is a JSON array of raw event objects. Important fields are:

- `EventName`: perf event identifier, such as `ASSISTS.HARDWARE`, `ASSISTS.PAGE_FAULT`, `OCR.STREAMING_WR.ANY_RESPONSE`, and `XQ.FULL_CYCLES`.
- `EventCode` and `UMask`: hardware event select and unit mask values used to program PMU counters.
- `Counter`: allowed programmable counter indexes. Most entries allow counters `0,1,2,3,4,5,6,7`; `XQ.FULL_CYCLES` and the Core-side streaming write event use `0,1,2,3`.
- `CounterMask`: optional counter mask. Only `XQ.FULL_CYCLES` uses `CounterMask: "1"`.
- `MSRIndex` and `MSRValue`: offcore response selector programming for OCR events. The streaming write events use MSRs `0x1a6,0x1a7` with values selecting full, partial, or any streaming writes.
- `SampleAfterValue`: default sampling period used by perf tooling.
- `Unit`: PMU unit selector, either `cpu_core` or `cpu_atom`.
- `Deprecated`: present on `LBR_INSERTS.ANY`, marking it as deprecated and aliasing it to `MISC_RETIRED.LBR_INSERTS`.
- `BriefDescription` and `PublicDescription`: short and extended user-facing documentation.

The defined events are:

- `ASSISTS.HARDWARE` (`cpu_core`, event `0xc1`, umask `0x4`): counts hardware assists/traps beyond specific FP, SSE-AVX mix, and A/D assists.
- `ASSISTS.PAGE_FAULT` (`cpu_core`, event `0xc1`, umask `0x8`): page fault assist event.
- `LBR_INSERTS.ANY` (`cpu_atom`, event `0xe4`, umask `0x1`): deprecated Atom event alias.
- `OCR.FULL_STREAMING_WR.ANY_RESPONSE` (`cpu_atom`, event `0xB7`, umask `0x1`, MSR value `0x800000010000`): full-cacheline streaming writes.
- `OCR.PARTIAL_STREAMING_WR.ANY_RESPONSE` (`cpu_atom`, event `0xB7`, umask `0x1`, MSR value `0x400000010000`): partial-cacheline streaming writes.
- `OCR.STREAMING_WR.ANY_RESPONSE` (`cpu_atom`, event `0xB7`, umask `0x1`, MSR value `0x10800`): Atom streaming writes.
- `OCR.STREAMING_WR.ANY_RESPONSE` (`cpu_core`, events `0x2A,0x2B`, umask `0x1`, MSR value `0x10800`): Core streaming writes.
- `XQ.FULL_CYCLES` (`cpu_core`, event `0x2d`, umask `0x1`, counter mask `1`): cycles when the uncore cannot accept further requests.

## Control flow

There is no executable control flow in the JSON file. The effective control flow is the perf event lifecycle:

1. perf's pmu-events generator reads this JSON for the Meteor Lake architecture.
2. Each object is converted into a generated event descriptor keyed by `EventName` and `Unit`.
3. When a user requests one of these events, or when a metric expression references it, perf resolves the event for the matching PMU unit.
4. perf programs the event select, umask, counter mask, allowed counter, and optional offcore-response MSR selector.
5. At runtime, PMU counts are sampled or counted according to `SampleAfterValue` and the selected perf command mode.
6. Deprecated metadata affects presentation and migration guidance for `LBR_INSERTS.ANY`.

Events with the same `EventName` can coexist because `Unit` distinguishes Core and Atom PMUs. `OCR.STREAMING_WR.ANY_RESPONSE` appears for both units with different event encodings.

## Dependencies

This file depends on the perf pmu-events JSON schema for raw events and on Meteor Lake PMU hardware semantics. The OCR entries depend on offcore response MSR programming support through `MSRIndex` and `MSRValue`. The Core streaming-write event depends on a two-part event code string, `0x2A,0x2B`, which perf must interpret as the correct offcore event programming form.

Metrics elsewhere can depend on these event names. In the inspected metric table, page fault, hardware-assist, and streaming-store names align with TMA helper and bottleneck metrics. The deprecated `LBR_INSERTS.ANY` depends on users and tooling migrating to `MISC_RETIRED.LBR_INSERTS`.

## Integration points

This file is consumed by the Linux `tools/perf/pmu-events` build pipeline and becomes part of the generated Meteor Lake event map. Integration points include:

- `perf list` exposing the event names, descriptions, deprecation state, PMU unit, and encodings.
- `perf stat -e` and `perf record -e` accepting these raw event aliases on compatible Meteor Lake systems.
- Metric expressions in `mtl-metrics.json` and other metric files resolving event names such as `ASSISTS.PAGE_FAULT` and `OCR.STREAMING_WR.ANY_RESPONSE`.
- Offcore response handling in perf programming the listed `MSRIndex` and `MSRValue` pairs.
- Hybrid CPU support selecting the `cpu_core` or `cpu_atom` PMU version when an event name is duplicated.

## Risks

The duplicated `OCR.STREAMING_WR.ANY_RESPONSE` name is correct only if `Unit` disambiguation is preserved throughout generation and runtime lookup. Any flattening by name alone could select the wrong event encoding.

Offcore MSR programming is sensitive. Incorrect `MSRIndex` or `MSRValue` values can produce counts for the wrong response class, and offcore events may compete for limited offcore response resources.

`LBR_INSERTS.ANY` is deprecated. Keeping it available helps compatibility, but new metrics or tests should avoid depending on the deprecated alias when the replacement event is available.

The `ASSISTS.PAGE_FAULT` entry has a terse `BriefDescription` with no `PublicDescription`, so users may need external architectural context to interpret counts.

Counter availability is constrained. Events listing only counters `0,1,2,3` can fail to group with other events on busy counter sets, while OCR events also require offcore selector resources.

## Test/build signals

The file parses as valid JSON with `jq empty`. Useful build and validation signals are:

- perf pmu-events generation accepts all eight objects without schema or duplicate-name errors.
- `perf list --details` shows the two assists events, OCR streaming write variants, `XQ.FULL_CYCLES`, and the deprecated status for `LBR_INSERTS.ANY`.
- `perf stat -e cpu_core/ASSISTS.PAGE_FAULT/` and representative OCR events resolve on Meteor Lake Core PMUs.
- `perf stat -e cpu_atom/OCR.STREAMING_WR.ANY_RESPONSE/` resolves on Atom PMUs, while the Core event uses the Core encoding.
- Offcore OCR events do not conflict unexpectedly when grouped, or they fail with clear scheduling diagnostics when hardware resources are exhausted.

No runtime PMU collection was performed for this research; validation was limited to JSON syntax and local structural inspection of fields, unit distribution, event encodings, MSR selectors, and deprecation metadata.
