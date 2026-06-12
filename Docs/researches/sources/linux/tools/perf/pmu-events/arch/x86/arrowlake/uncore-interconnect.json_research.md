# Research: sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/uncore-interconnect.json

## Purpose

`uncore-interconnect.json` defines Arrow Lake uncore interconnect events for perf. It provides five `HAC_ARB` events for tracking coherent request tracker traffic and arbitration transactions.

The events describe demand reads, all transactions, read transactions, write transactions, and all tracker requests at package scope.

## Important APIs and Data Structures

The file is a JSON array of five event dictionaries. Entries use `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, `Unit`, and `PerPkg`.

All entries use `Unit: HAC_ARB`, `Counter: 0,1`, and `PerPkg: 1`. The event families are `UNC_HAC_ARB_REQ_TRK_REQUEST`, `UNC_HAC_ARB_TRANSACTIONS`, and `UNC_HAC_ARB_TRK_REQUESTS`.

The transaction entries share `EventCode: 0x80` with masks for all, reads, and writes. Request-tracker entries use `EventCode: 0x81`.

## Control Flow

The JSON has no internal control flow. The perf pmu-events generator converts each dictionary into a named uncore event descriptor. At runtime, perf maps selected event names to the Arrow Lake `HAC_ARB` uncore PMU, programs the event code and mask, and aggregates the package-level count.

## Dependencies

The file depends on perf's uncore event parser, the `HAC_ARB` PMU unit name, and package-level aggregation via `PerPkg`. It also depends on the hardware's distinction between transaction classes and request tracker classes, which is represented only through event code and mask metadata here.

Derived metrics or user workflows that estimate interconnect traffic depend on the event names remaining stable.

## Integration Points

The events integrate with `perf list`, `perf stat -e`, and any Arrow Lake metric expression that needs uncore interconnect traffic. They complement `uncore-cache.json`, which observes CBO TOR allocation, and `uncore-memory.json`, which observes memory-controller activity.

Because these are uncore events, integration must respect package scope and PMU instance enumeration rather than per-core scheduling.

## Risks

The main risk is misclassification of read/write/all transaction masks. Since several entries share a unit and event code, a `UMask` error would still parse and schedule but would report the wrong traffic class.

Another risk is assuming these events exist on every Arrow Lake platform. Perf must handle missing `HAC_ARB` PMUs gracefully, and reports should distinguish unavailable events from zero traffic.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/uncore-interconnect.json` reports 5 entries.
- Every entry has `Unit: HAC_ARB`, `Counter: 0,1`, and `PerPkg: 1`.
- The expected event names are `UNC_HAC_ARB_REQ_TRK_REQUEST.DRD`, `UNC_HAC_ARB_TRANSACTIONS.ALL`, `UNC_HAC_ARB_TRANSACTIONS.READS`, `UNC_HAC_ARB_TRANSACTIONS.WRITES`, and `UNC_HAC_ARB_TRK_REQUESTS.ALL`.
- Perf build generation should reject JSON syntax errors and expose the names in generated tables.
- Runtime smoke tests should verify `perf list` visibility and package-level collection on systems with the Arrow Lake `HAC_ARB` uncore PMU.
