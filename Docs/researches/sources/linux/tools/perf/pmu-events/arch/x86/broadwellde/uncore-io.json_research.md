# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellde/uncore-io.json

## Purpose

`uncore-io.json` defines 62 Broadwell-DE perf PMU event descriptions for the R2PCIe uncore block. The events expose counters for PCIe-facing ring traffic, IIO credits, R2 receive/transmit ring occupancy, stalls, clock ticks, and backpressure/nack behavior. This file is data consumed by perf's PMU event table generation path; it does not implement executable logic.

## Important APIs/Data Structures

The top-level structure is a JSON array of event objects. Each object represents one perf event alias with fields drawn from the perf PMU events schema:

- `EventName`: user-visible perf event alias, such as `UNC_R2_CLOCKTICKS`, `UNC_R2_RING_AD_USED.ALL`, or `UNC_R2_TxR_NACK_CW.DN_AD`.
- `EventCode`: hardware event select value when the event requires one.
- `UMask`: subevent mask used to distinguish ring direction, polarity, credit class, or queue condition variants.
- `Counter`: supported hardware counters, usually `0,1,2,3`, with some credit events limited to `0,1`.
- `Unit`: always `R2PCIe`, binding these aliases to the R2PCIe uncore PMU unit.
- `PerPkg`: always `1`, marking the event as package-scoped rather than per logical CPU.
- `BriefDescription` and sometimes `PublicDescription`: help text surfaced through perf event listing/documentation flows.

The event families include `UNC_R2_IIO_CREDIT`, `UNC_R2_IIO_CREDITS_ACQUIRED`, `UNC_R2_IIO_CREDITS_USED`, ring usage families for `AD`, `AK`, `BL`, and `IV`, `RxR` and `TxR` queue state events, SBO credit events, and stall/nack events.

## Control Flow

There is no runtime control flow inside this file. The effective flow is data-driven:

1. Perf's PMU events tooling parses this JSON array.
2. Each object is validated against the expected event-table field names.
3. Event aliases are generated for the Broadwell-DE model.
4. At runtime, a user selecting an alias causes perf to program the R2PCIe uncore PMU with the event code, optional umask, package scope, and counter constraints from the object.

Within the data, related variants are represented as repeated entries sharing `EventCode` and differing by `EventName` suffix and `UMask`; for example ring usage variants distinguish clockwise/counterclockwise and even/odd polarity with masks.

## Dependencies

This file depends on perf's PMU events JSON schema and on Broadwell-DE hardware definitions for the R2PCIe uncore unit. It also depends on the surrounding architecture/model mapping that selects the `arch/x86/broadwellde` event directory for the running CPU. The file itself references no local code symbols, but its field names must match what the perf table generator expects.

## Integration Points

The main integration point is the perf PMU event database under `tools/perf/pmu-events`. Generated tables make these aliases available through commands such as `perf list` and perf stat/record event selection on supported systems. The `Unit: R2PCIe` value must match the uncore PMU unit naming used by the Broadwell-DE perf infrastructure so that event aliases are attached to the right hardware PMU. The `PerPkg` field indicates that measurements are package-level, which affects aggregation and user interpretation.

## Risks

Schema risk is concentrated in field spelling and value formatting: invalid JSON, malformed hex strings, or unexpected field names would break generation or produce missing aliases. Hardware risk comes from incorrect `EventCode`, `UMask`, `Counter`, or `Unit` values, which could silently measure the wrong R2PCIe condition. Interpretation risk is high for compound ring and credit events because similarly named variants differ only by suffix and mask. Some descriptions are terse and repeat the event name, so users may need hardware documentation to understand exact semantics.

## Test/Build Signals

Useful validation signals include JSON parsing with `jq`, perf PMU event generation, and perf event-listing tests that confirm aliases appear under the Broadwell-DE model. Basic structural checks from this source show 62 event objects, all with `Unit` set to `R2PCIe`, and fields limited to `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit`. Runtime confidence requires Broadwell-DE hardware or a perf PMU event test harness capable of selecting this model.
