# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/uncore-io.json

## Purpose

This file is a Broadwell-X perf PMU event table for uncore I/O traffic around the R2PCIe agent. It gives Linux perf named events for R2PCIe clockticks, IIO credit flow, ring usage, receive/transmit ring pressure, SBO credits, and NACK/stall conditions.

The table is declarative JSON data rather than executable code. Its purpose is to let perf translate names such as `UNC_R2_IIO_CREDITS_USED.NCB`, `UNC_R2_RING_AD_USED.ALL`, and `UNC_R2_TxR_NACK_CW.UP_BL` into the hardware event select, unit mask, counter constraint, package scope, and unit needed to program Broadwell-X uncore counters.

## Important APIs and Data Structures

The top-level structure is a JSON array with 62 event objects. Every object has `EventName`, `BriefDescription`, `Counter`, `EventCode`, `PerPkg`, and `Unit`; 61 objects have `UMask`; 58 have `PublicDescription`.

Important fields are:

- `EventName`: perf-visible event name, mostly in the `UNC_R2_*` namespace.
- `Unit`: always `R2PCIe`, selecting the Broadwell-X R2PCIe uncore PMU block.
- `EventCode`: hardware event selector, such as `0x7` for AD-ring usage or `0x33` for IIO credits acquired.
- `UMask`: subevent selector for message class, direction, polarity, ring lane, or credit type.
- `Counter`: allowed programmable counter indexes. Most events use `0,1,2,3`, but several credit and queue occupancy events are restricted to `0`, `0,1`, or `0,1`.
- `PerPkg`: always `1`, so events are package-scoped uncore measurements.
- `PublicDescription`: hardware semantics for the event, especially credit classes and ring-use definitions.

The main event families are `UNC_R2_CLOCKTICKS`, `UNC_R2_IIO_CREDIT`, `UNC_R2_IIO_CREDITS_ACQUIRED`, `UNC_R2_IIO_CREDITS_USED`, `UNC_R2_RING_AD_USED`, `UNC_R2_RING_AK_BOUNCES`, `UNC_R2_RING_AK_USED`, `UNC_R2_RING_BL_USED`, `UNC_R2_RING_IV_USED`, `UNC_R2_RxR_*`, `UNC_R2_SBO0_*`, `UNC_R2_STALL_NO_SBO_CREDIT`, `UNC_R2_TxR_*`, and `UNC_R2_TxR_NACK_CW`.

## Control Flow

There is no internal control flow. Perf's data-driven flow is:

1. The pmu-events tooling parses this JSON table as part of the Broadwell-X event database.
2. Each event object is converted into generated perf event metadata.
3. At runtime, perf matches a user-requested `EventName` against the generated table.
4. The selected descriptor tells perf to program the `R2PCIe` uncore PMU with its `EventCode`, optional `UMask`, and valid `Counter` set.
5. The counter reports package-level R2PCIe activity because `PerPkg` is set on every event.

Within the data, event families encode flow by naming and masks. Ring events split AD, AK, BL, and IV traffic by clockwise/counterclockwise direction and even/odd polarity. Credit events distinguish PRQ, ISOCH, DRS, NCB, and NCS classes. TxR/RxR/SBO groups expose queue occupancy, inserts, full/non-empty cycles, and no-credit stalls.

## Dependencies

This file depends on the Linux perf pmu-events JSON schema and the Broadwell-X uncore PMON programming model for the R2PCIe unit. The raw event codes, masks, counter constraints, and package scoping must match the processor's R2PCIe hardware definitions.

It also depends on perf's uncore PMU support recognizing `R2PCIe` as a valid unit name for Broadwell-X and preserving string-encoded numeric fields such as `EventCode`, `UMask`, and `Counter`. Sibling Broadwell-X JSON files provide other PMU topics, but this file's scope is limited to R2PCIe I/O events.

## Integration Points

The primary integration point is `tools/perf/pmu-events`, where this JSON is folded into Broadwell-X generated event maps. `perf list` can show the event names and descriptions, while `perf stat` or similar commands can select the events by name on matching hardware.

`Unit` binds each descriptor to the R2PCIe PMU, `Counter` constrains event scheduling, and `PerPkg` tells perf this is package-level uncore data. The public descriptions also integrate as user-facing documentation for interpreting IIO credit acquisition/use, ring stop activity, queue fullness, and NACK direction.

## Risks

The main risk is silent bad measurement from a wrong encoding. Many entries share the same `EventCode` and differ only by `UMask`; swapping a mask can leave perf output syntactically valid while counting a different message class, direction, or ring polarity.

Counter constraints are important. Occupancy events such as `UNC_R2_RxR_OCCUPANCY.DRS`, `UNC_R2_SBO0_CREDIT_OCCUPANCY.*`, and `UNC_R2_TxR_CYCLES_*` are narrower than the common `0,1,2,3` set. Relaxing them could make perf schedule events on counters the hardware does not support.

Descriptions contain interpretation details that are not captured by the raw fields. For example, ring usage includes packets passing through or being sunk but excludes packets sent from the ring stop, and NCB/NCS/DRS credit classes have different traffic meanings. Losing those descriptions would make correct use harder even if the JSON still parses.

## Test and Build Signals

`jq empty sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/uncore-io.json` succeeds, confirming JSON syntax.

Structural signals from the current file:

- 62 event objects.
- 62 `R2PCIe` unit entries.
- 62 records with `EventName`, `BriefDescription`, `Counter`, `EventCode`, `PerPkg`, and `Unit`.
- 61 records with `UMask`; `UNC_R2_CLOCKTICKS` is the unmasked clock event.
- 58 records with `PublicDescription`.
- All records have `PerPkg` set to `1`.

Future validation should check that event names remain unique, the R2PCIe unit name is preserved, counter restrictions are unchanged unless hardware documentation requires it, and perf's pmu-events generation accepts the table after edits.
