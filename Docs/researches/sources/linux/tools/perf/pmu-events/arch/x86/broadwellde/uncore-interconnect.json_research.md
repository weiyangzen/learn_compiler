# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellde/uncore-interconnect.json

## Purpose

This file is a Broadwell-DE x86 perf PMU event table for uncore interconnect monitoring. It declares 70 JSON event records used by Linux `perf` to expose symbolic names for interconnect, IRP, and UBOX hardware counters. Like the adjacent PMU event files, it is declarative data rather than executable code.

The table covers two uncore units:

- `IRP`: 55 events for interconnect request path activity, including coherent operations, transactions, snoop responses, RxR/TxR queue insertion, occupancy, full-cycle, stall-credit, and miscellaneous fastpath/secondary-transfer events.
- `UBOX`: 15 events for UBox/system-agent style signals, including filter matches, event messages, U2C events, package hold cycles, and RACU requests.

## Important APIs and Data Structures

The file is a top-level JSON array. Each object is an event definition for the perf PMU event infrastructure. The common fields are:

- `EventName`: symbolic perf event name, for example `UNC_I_COHERENT_OPS.DRD` or `UNC_U_U2C_EVENTS.NMI`.
- `BriefDescription`: short description for event listings.
- `PublicDescription`: longer documentation, present for every event in this file.
- `EventCode`: optional hexadecimal event select value. `UNC_I_CLOCKTICKS` omits this field.
- `UMask`: optional hexadecimal subevent mask. One UBOX event and several IRP base/occupancy events omit it.
- `Counter`: counter availability, always `"0,1"` in this file.
- `Unit`: either `IRP` or `UBOX`.
- `PerPkg`: set to `"1"` throughout, marking package-level uncore accounting.

Important event families include:

- IRP cache/occupancy: `UNC_I_CACHE_TOTAL_OCCUPANCY.ANY`, `UNC_I_CACHE_TOTAL_OCCUPANCY.SOURCE`, and `UNC_I_CLOCKTICKS`.
- IRP coherent operations and transactions: `UNC_I_COHERENT_OPS.*` and `UNC_I_TRANSACTIONS.*`.
- IRP receive/transmit pressure: `UNC_I_RxR_BL_*`, `UNC_I_RxR_AK_INSERTS`, `UNC_I_TxR_*`.
- IRP snoop and miscellaneous behavior: `UNC_I_SNOOP_RESP.*`, `UNC_I_MISC0.*`, and `UNC_I_MISC1.*`.
- UBOX events: `UNC_U_FILTER_MATCH.*`, `UNC_U_EVENT_MSG.DOORBELL_RCVD`, `UNC_U_U2C_EVENTS.*`, `UNC_U_PHOLD_CYCLES.ASSERT_TO_ACK`, and `UNC_U_RACU_REQUESTS`.

## Control Flow

There is no internal control flow. The data-driven flow in perf is:

1. The Broadwell-DE PMU event loader reads this JSON array.
2. Event records are indexed by `EventName` and associated with their `Unit`, `EventCode`, `UMask`, and `Counter` constraints.
3. perf listing commands display the descriptions and available event names.
4. perf counting commands resolve user-selected names to hardware encodings and program a valid `0` or `1` counter on the relevant `IRP` or `UBOX` PMU.

The main structural pattern is event-code sharing across subevents. For example, `UNC_I_COHERENT_OPS.*` entries share event code `0x13` with different masks, `UNC_I_MISC0.*` share `0x14`, `UNC_I_MISC1.*` share `0x15`, `UNC_I_TRANSACTIONS.*` share `0x16`, `UNC_I_SNOOP_RESP.*` share `0x17`, `UNC_U_FILTER_MATCH.*` share `0x41`, and `UNC_U_U2C_EVENTS.*` share `0x43`.

## Dependencies

The file depends on perf's PMU event JSON reader and the Broadwell-DE uncore PMU naming/encoding contract. It has no code imports or direct calls. Practical dependencies include:

- perf support for package-level uncore PMU units named `IRP` and `UBOX`.
- Parser support for event records that omit `EventCode` for clock tick events.
- Parser support for event records that omit `UMask` when the event does not need a subevent mask.
- Hardware compatibility with Broadwell-DE event select and mask values.

Every event includes `PublicDescription`, which makes this file more self-documenting than some neighboring event tables.

## Integration Points

This file lives under `tools/perf/pmu-events/arch/x86/broadwellde/` and integrates with the Broadwell-DE event map used by perf. Its events become user-facing names in perf tooling and generated PMU lookup tables.

The key integration points are:

- Event discovery through `perf list`, using `EventName`, `BriefDescription`, and `PublicDescription`.
- Counter programming through `perf stat` and similar flows, using `Unit`, `EventCode`, `UMask`, `Counter`, and `PerPkg`.
- Architecture/model selection that chooses Broadwell-DE events for matching x86 systems.
- JSON schema or build-time validation used by perf to reject malformed event definitions.

## Risks

- Incorrect event codes or masks would lead to wrong measurements even if JSON syntax is valid.
- `UNC_I_CLOCKTICKS` omits `EventCode`; this must remain compatible with perf's event parser and Broadwell-DE clock-event handling.
- `Counter` is consistently `"0,1"`; adding an event with a different counter set would need validation against the hardware PMU unit.
- UBOX and IRP events are mixed in one file. Any consumer grouping only by filename instead of `Unit` could program events against the wrong PMU.
- Some descriptions contain hardware-specific queue/filter semantics, such as selecting a source port through `IRP_PmonFilter.OrderingQ`. perf exposes the event but does not necessarily enforce every described runtime filter requirement.

## Test and Build Signals

Useful validation signals for this file are:

- JSON syntax validation succeeds with `jq`.
- The top-level value is an array with 70 event records.
- All records contain `EventName`, `BriefDescription`, `Counter`, `Unit`, `PerPkg`, and `PublicDescription`.
- Unique units are exactly `IRP` and `UBOX`.
- Common schema keys observed are `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit`.
- `Counter` is consistently `"0,1"`.
- Expected optional-field gaps are present: `UNC_I_CLOCKTICKS` has no `EventCode`, and several events do not require `UMask`.
- Build-level checks should include perf PMU event table generation and smoke listing for representative events such as `UNC_I_COHERENT_OPS.DRD`, `UNC_I_TRANSACTIONS.READ`, `UNC_I_SNOOP_RESP.HITM`, `UNC_U_FILTER_MATCH.STATE`, and `UNC_U_U2C_EVENTS.*`.
