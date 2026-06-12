# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswellx/uncore-io.json

## Purpose

This file defines HaswellX uncore I/O performance events for Linux `perf`'s PMU event database. It is a JSON array of 59 event descriptors for the `R2PCIe` uncore unit, covering clock ticks, IIO credits, ring usage, ring bounces, receive/transmit ring pressure, SBO credit behavior, and NACK/stall conditions.

The data lets perf expose named events such as `UNC_R2_RING_AD_USED.CW_EVEN` or `UNC_R2_IIO_CREDITS_ACQUIRED.NCB` without users needing to know the raw event code, unit mask, counter constraints, or package scope.

## Important APIs/Data Structures

The important structure is the per-event JSON object consumed by perf's PMU event tooling. Objects use these fields:

- `EventName`: the symbolic perf event name. Names are grouped by uncore family and qualifier, for example `UNC_R2_IIO_CREDIT.PRQ_QPI0`.
- `EventCode`: the hardware event selector when required.
- `UMask`: the event mask that selects a direction, message class, polarity, queue, or response type.
- `Counter`: allowed physical counters, commonly `0,1,2,3`, with narrower `0,1` constraints for IIO credit events.
- `Unit`: always `R2PCIe`, binding these records to the R2 PCIe uncore PMU.
- `PerPkg`: always `1`, indicating package-level uncore events.
- `BriefDescription` and `PublicDescription`: user-facing summaries surfaced by perf list and generated documentation.

Main event families include `UNC_R2_CLOCKTICKS`, `UNC_R2_IIO_CREDIT`, `UNC_R2_IIO_CREDITS_ACQUIRED`, `UNC_R2_IIO_CREDITS_USED`, `UNC_R2_RING_AD_USED`, `UNC_R2_RING_AK_USED`, `UNC_R2_RING_BL_USED`, `UNC_R2_RING_IV_USED`, `UNC_R2_RxR_*`, `UNC_R2_TxR_*`, `UNC_R2_SBO0_*`, and `UNC_R2_STALL_NO_SBO_CREDIT`.

## Control Flow

There is no executable control flow in this file. Runtime behavior is data-driven:

1. Perf build tooling parses the JSON event array for the HaswellX x86 architecture.
2. The parser maps each object into generated PMU event tables.
3. At runtime, perf resolves an event name against those tables.
4. Perf programs the `R2PCIe` PMU using `EventCode`, optional `UMask`, counter constraints, and package scope.
5. The kernel/hardware counts the requested uncore condition on the selected counter.

Within the data, event families encode measurement dimensions. Ring usage events split by ring type (`AD`, `AK`, `BL`, `IV`), direction (`CW`, `CCW`), and polarity (`EVEN`, `ODD`). IIO credit events split by QPI path or message class such as `DRS`, `NCB`, and `NCS`.

## Dependencies

This file depends on perf's PMU event JSON schema and the surrounding architecture map that associates `arch/x86/haswellx` files with HaswellX systems. It also depends on kernel support for the `R2PCIe` uncore PMU and hardware definitions matching the listed event codes and masks.

No code is imported by this JSON file. Its semantic dependencies are the field names expected by perf's event generation scripts and the HaswellX hardware event encoding.

## Integration Points

The file integrates with:

- `tools/perf/pmu-events` JSON generation and validation scripts.
- Perf list output, where `BriefDescription` and `PublicDescription` describe the events.
- Perf stat/record event resolution, where `EventName` maps to raw uncore encodings.
- HaswellX uncore PMU drivers that expose `R2PCIe` counters per package.
- Other HaswellX PMU event JSON files in the same directory, which together define a model-specific event catalog.

## Risks

Counter restrictions are a key risk. Some credit events only allow counters `0,1`, while many ring events allow `0,1,2,3`; if those constraints are wrong, perf may schedule events onto invalid counters or reject valid combinations.

The file has many closely related masks for ring direction and polarity. A swapped `UMask` can silently report the wrong traffic direction. The descriptions also use hardware-specific terminology (`NCB`, `NCS`, `SBO`, `TxR`, `RxR`) that may be hard for users to interpret without the public descriptions.

Because all events are package scoped, users may misread counts as core-local. Any integration that aggregates per-CPU output should preserve the package-level semantics.

## Test/Build Signals

Useful signals for this file are JSON syntax validation, perf PMU event table generation, and `perf list` visibility on a build that includes HaswellX events. The file parsed successfully with `jq`, contains 59 event objects, uses the expected `R2PCIe` unit throughout, and includes the expected schema fields: `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit`.

