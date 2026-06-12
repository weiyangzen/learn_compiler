# Research: sources/linux/tools/perf/pmu-events/arch/x86/knightslanding/uncore-io.json

## Purpose

This JSON file defines Intel Knights Landing uncore I/O PMU events for the M2PCIe unit in perf's x86 event database. It focuses on traffic between the M2PCIe block and the CMS fabric, exposing queue fullness, queue non-empty cycles, egress inserts, and ingress queue activity.

The file contains 24 event descriptors, all tagged `Unit: M2PCIe` and `PerPkg: 1`.

## Important APIs/Data Structures

The file is a JSON array of perf event descriptors. The key fields are `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `Unit`, and `PerPkg`. `EventCode` identifies the M2PCIe event group and `UMask` identifies the channel or message class.

Event families are:

- `UNC_M2P_EGRESS_CYCLES_FULL.*`: cycles when the egress queue toward CMS is full for AD, AK, or BL lanes.
- `UNC_M2P_EGRESS_CYCLES_NE.*`: cycles when the egress queue is not empty for AD, AK, or BL lanes.
- `UNC_M2P_EGRESS_INSERTS.*`: messages inserted into the egress queue, including AD, AK, AK credit, and BL variants.
- `UNC_M2P_INGRESS_CYCLES_NE.*`: ingress not-empty cycles for all traffic and CBO-related classes such as IDI, NCB, and NCS.

The `Counter` field differs by family: full-cycle and insert events allow counters `0,1,2,3`, while egress not-empty events are constrained to `0,1`.

## Control Flow

There is no executable control flow in the file. Perf reads the descriptor table during pmu-events generation and later resolves named events to M2PCIe hardware selectors. At runtime, a user selects a name such as `UNC_M2P_EGRESS_INSERTS.AD_0`; perf maps it to event code `0x24`, the AD lane mask, package scope, and the M2PCIe uncore PMU.

The subevent suffixes encode the traffic class and lane. Users combine related events manually or through metrics to compare egress fullness, occupancy proxies, and insertion rates.

## Dependencies

The file depends on perf's pmu-events schema, the Knights Landing M2PCIe uncore PMU, and kernel support for exposing that PMU to perf. It also depends on KNL-specific meanings for AD, AK, BL, AK credit, CBO IDI, CBO NCB, and CBO NCS traffic labels.

The `PerPkg` field is important because the I/O fabric events are package-level uncore counts. Consumers should not treat them as per-thread or per-core events.

## Integration Points

The descriptors integrate with perf's Knights Landing x86 event map and show up through `perf list` as named uncore I/O events. They can be used with `perf stat` to analyze PCIe/fabric queue pressure, especially when correlated with CHA uncore events from `uncore-cache.json` and memory-controller events from `uncore-memory.json`.

The `Unit: M2PCIe` tag is the central integration point because it routes programming to the M2PCIe PMU instead of CHA, iMC, EDC, or core counters.

## Risks

Incorrect masks would move counts between AD, AK, BL, and credit subchannels without producing a syntax error. Counter constraints are also a risk: `UNC_M2P_EGRESS_CYCLES_NE.*` permits only counters `0,1`, so changes that broaden or drop that constraint could cause scheduling failures or invalid measurements.

The descriptions contain repeated wording and minor duplicated phrases, which does not break perf but can make user-facing documentation harder to interpret. Users also need to avoid treating full-cycle, not-empty-cycle, and insert counts as the same kind of quantity.

## Test/Build Signals

Useful signals include clean JSON parsing, successful perf pmu-events generation, and `perf list` exposing all 24 `UNC_M2P_*` events. On KNL hardware, `perf stat` should accept representative events from each family and schedule them on M2PCIe counters with package-level aggregation.

Schema checks should verify that all descriptors retain `Unit: M2PCIe`, `PerPkg: 1`, and the intended counter constraints for each family.
