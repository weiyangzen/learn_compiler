# Research: sources/linux/tools/perf/pmu-events/arch/x86/jaketown/uncore-io.json

## Purpose

This file defines Jaketown uncore I/O PMU events for the `R2PCIe` unit. It contains 36 event records focused on R2PCIe clocking, IIO credit usage, ring utilization, ingress occupancy, transmit-ring fullness, and NACK behavior.

The table gives perf named aliases for observing how traffic moves between ring structures and the integrated I/O path. It is especially useful for diagnosing PCIe/IIO pressure, credit starvation, and ring direction or polarity utilization.

## Important APIs/Data Structures

The file is a JSON array of event objects using the standard perf PMU event schema:

- `EventName`: alias used by perf, such as `UNC_R2_CLOCKTICKS`, `UNC_R2_IIO_CREDITS_ACQUIRED.NCB`, `UNC_R2_RING_BL_USED.CCW_ODD`, or `UNC_R2_TxR_NACKS.AD`.
- `EventCode`: hardware event select. The clock event uses `0x1`; grouped credit, ring, ingress, and transmit events use their own event selects.
- `UMask`: subevent mask for most grouped events. It distinguishes DRS/NCB/NCS credit classes, clockwise/counterclockwise and even/odd ring lanes, or AD/AK/BL ring classes.
- `Counter`: legal counter set. Most events use `0,1`, `0,1,2,3`, or only `0`.
- `Unit`: always `R2PCIe`.
- `PerPkg`: always `1`, so the aliases are package-scoped uncore events.
- `BriefDescription` and `PublicDescription`: text consumed by perf list/help output.

The core event families are `UNC_R2_IIO_CREDITS_*`, `UNC_R2_RING_*_USED`, `UNC_R2_RxR_*`, and `UNC_R2_TxR_*`.

## Control Flow

The file has no executable control flow. Perf consumes it declaratively:

1. Load each JSON object for the Jaketown event map.
2. Register the `EventName` as an alias for the `R2PCIe` unit.
3. Encode `EventCode` plus any `UMask` into the raw event selector.
4. Respect `Counter` when assigning hardware counters.
5. Expose descriptions to users through event listing and documentation paths.

The suffixes on names, such as `.DRS`, `.NCB`, `.NCS`, `.CW_EVEN`, `.CCW_ODD`, `.AD`, `.AK`, and `.BL`, represent separate aliases sharing a base event family rather than conditional behavior in this file.

## Dependencies

The data depends on perf's pmu-events JSON parser and generated event-table build process. It also depends on the Jaketown uncore `R2PCIe` PMU existing with compatible event select and mask semantics.

The descriptions assume hardware concepts from the R2PCIe/IIO path: BL ingress buffers, NCB and NCS message classes, AD/AK/BL rings, and ring-stop pass-by/sink traffic.

## Integration Points

This table integrates with perf's architecture-specific PMU event database. On a supported system, `perf list` should expose these aliases under uncore/R2PCIe event groups, and tools such as `perf stat` can use them to monitor I/O traffic.

It complements `uncore-interconnect.json`, which includes broader QPI/R3/IRP/UBOX interconnect events. The R2PCIe data here gives a narrower view of IIO credits and R2 ring behavior.

## Risks

The main correctness risk is mask confusion between traffic classes. `DRS`, `NCB`, and `NCS` variants use different masks but share descriptions, so a wrong `UMask` would be hard to detect from text alone.

Some aliases are restricted to counter `0`, while others allow more counters. A consumer that ignores `Counter` may schedule invalid event combinations.

The `UNC_R2_RING_IV_USED.ANY` description notes programming-dependent direction choice and recommends setting both UP and DN bits for a polarity in general. This means raw counts may be misleading if users do not understand platform programming.

## Test/Build Signals

The file parses cleanly as JSON with `jq` and contains a single unit value, `R2PCIe`.

Good build signals are successful pmu-events table generation and `perf list` exposing representative aliases from each family: `UNC_R2_CLOCKTICKS`, `UNC_R2_IIO_CREDITS_REJECT.NCB`, `UNC_R2_RING_AD_USED.CW_EVEN`, `UNC_R2_RxR_CYCLES_NE.DRS`, and `UNC_R2_TxR_NACKS.BL`.

Runtime validation on matching hardware should check that counter-restricted events fail or schedule according to their `Counter` fields and that the same base event with different masks can be selected as distinct aliases.
