# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelake/uncore-interconnect.json

## Purpose

This file defines Ice Lake uncore interconnect/arbiter events for Linux `perf`. It contains two per-package ARB-unit records that count coherent tracker allocations and total outgoing tracker allocations.

## Important APIs/Data Structures

The top-level structure is a JSON array with two event records. The records use uncore-specific keys: `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, and `BriefDescription`. Both entries target `Unit` `ARB`, use `Counter` `1`, and set `PerPkg` to `1`, meaning the events are package-level uncore events rather than per-thread core events.

The event names are `UNC_ARB_COH_TRK_REQUESTS.ALL` and `UNC_ARB_TRK_REQUESTS.ALL`. The first counts coherent request tracker allocations, while the second counts all outgoing tracker allocations including coherent and non-coherent traffic.

## Control Flow

Perf parses the array as uncore PMU metadata. Event selection maps the user-visible name to an ARB uncore PMU event code and umask, then schedules it on the package-level uncore PMU counter rather than a core PMU counter. The file is declarative and has no procedural control flow.

## Dependencies

The records depend on the Ice Lake uncore ARB PMU and on perf's uncore event-table support for `Unit` and `PerPkg` fields. They are complementary to core offcore response events in `memory.json` and `other.json`, but count uncore tracker allocations at the ARB unit rather than core-side OCR request filters.

## Integration Points

These events integrate with `perf list` and `perf stat` for package-level interconnect pressure analysis. They can help correlate core-side memory/offcore behavior with uncore tracker allocation pressure. The `Unit` value is the key integration hook that routes the event to the correct uncore PMU instance.

## Risks

The file is small, so most risk is schema/routing related. If `Unit` or `PerPkg` is ignored, perf could expose the event incorrectly as a core event or fail to locate the ARB PMU. The fixed `Counter` value suggests limited scheduling flexibility; grouping both events or mixing them with other ARB events may be constrained by hardware counter availability.

## Test/Build Signals

`jq` parses the file successfully as a two-entry array. Validation should confirm generated uncore tables preserve `Unit=ARB` and `PerPkg=1`. Runtime testing requires Ice Lake hardware with the ARB uncore PMU exposed and should check `perf list` plus a simple `perf stat -e UNC_ARB_TRK_REQUESTS.ALL` style run.
