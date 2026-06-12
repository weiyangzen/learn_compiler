# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivytown/uncore-io.json

## Purpose

This file defines IvyTown uncore I/O performance events for the R2PCIe unit. It gives perf's PMU event table the names, encodings, counter constraints, package scope, and descriptions needed to expose R2PCIe clock, IIO credit, virtual ring, transmit, and receive-side measurements through symbolic event names.

## Important APIs/data structures

The file is a JSON array of event descriptor objects. The important fields are `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `BriefDescription`, and optional `PublicDescription`.

All 61 entries use `Unit: "R2PCIe"` and `PerPkg: "1"`, so they describe package-level uncore counters rather than per-thread core events. Most events support generic counters `0,1,2,3`, while IIO credit events are restricted to counters `0,1`.

The main event families are `UNC_R2_CLOCKTICKS`, `UNC_R2_IIO_CREDITS_*`, `UNC_R2_RING_AD_USED`, `UNC_R2_RING_AK_USED`, `UNC_R2_RING_BL_USED`, `UNC_R2_RING_IV_USED`, `UNC_R2_TxR_*`, and `UNC_R2_RxR_*`.

## Control flow

There is no executable control flow in this source. At build or table-generation time, perf tooling parses the JSON array, validates descriptor syntax, and turns each object into a discoverable event. At runtime, a user selecting one of these event names causes perf to program the R2PCIe PMU using the descriptor's event code, unit mask, and counter restrictions.

The fine-grained ring entries encode direction and virtual-ring polarity in the event suffix and `UMask`. Aggregate direction entries such as `.CW` and `.CCW` combine masks, while suffixes like `.CW_VR0_EVEN` select one virtual ring and polarity.

## Dependencies

This metadata depends on perf's pmu-events JSON schema and on the IvyTown uncore PMU driver understanding the `R2PCIe` unit. It also depends on Intel IvyTown event encodings for event codes such as `0x7`, `0x8`, `0x9`, and `0xc`, and on perf preserving `PerPkg` so the event is reported at package scope.

## Integration points

The descriptors integrate with perf list output, symbolic event lookup, and `perf stat`/`perf record` event programming for IvyTown systems. They are also potential inputs to higher-level metric formulas that need R2PCIe utilization or IIO credit pressure, although this file itself only declares raw events.

## Risks

The ring events are easy to misinterpret because they count cycles in which traffic is passing or being sunk at a ring stop, not cycles when the local stop is sending. Direction and virtual-ring masks must stay correct because aggregate masks are composed from the same bit fields as the detailed variants.

Credit events mix occupancy-style cycle counts (`CREDITS_USED`) with transaction-style counts (`CREDITS_ACQUIRED` and `CREDITS_REJECT`), so derived analysis must not treat every event as the same unit. Counter restrictions on the IIO credit events also create scheduling constraints when several R2PCIe events are grouped.

## Test/build signals

A useful validation signal is that the file parses as a JSON array with 61 entries and all entries have `Unit: "R2PCIe"`. Build-time perf pmu-events checks should reject malformed event encodings, unknown fields, or duplicate event names. Runtime confidence comes from `perf list` exposing `UNC_R2_*` names on matching IvyTown hardware and from `perf stat` being able to schedule the requested events without counter-conflict errors.
