# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power9/floating-point.json

## Purpose

This file provides a small POWER9 PMU event group under the floating-point category. Despite the category name, its 6 records cover a mixed set of marked memory latency, IFU memory locality thresholding, radix page walk cache reloads, completion flushes, marked DERAT misses, and threshold-not-met state.

## Important APIs/Data Structures

The source is a JSON array of event descriptors with `EventCode`, `EventName`, and `BriefDescription`.

The records are `PM_MRK_DATA_FROM_L2_DISP_CONFLICT_LDHITST_CYC`, `PM_MEM_LOC_THRESH_IFU`, `PM_RADIX_PWC_L2_PDE_FROM_L2`, `PM_FLUSH_COMPLETION`, `PM_MRK_DERAT_MISS_64K`, and `PM_THRESH_NOT_MET`. These names expose event identity to perf and any metric expressions. The descriptions are the only in-file documentation for why each event belongs in this group.

## Control Flow

There is no runtime logic in this JSON file. Perf tooling reads the array, builds an event map keyed by `EventName`, and uses `EventCode` when programming the PMU counter requested by a user or metric expression.

Because the file has only event descriptors and no metric expressions, there is no dependency ordering among records inside the file.

## Dependencies

The file depends on the POWER9 PMU event schema and on the parser accepting the standard event keys. It also depends on POWER9 definitions for marked load cycles, IFU speculation thresholding, radix page walk cache levels, and DERAT miss page sizes.

No record directly references another record in this file. Downstream metrics may reference these names, so spelling and event-code stability matter.

## Integration Points

The events integrate with perf's POWER9 event catalog and can be shown or selected as named events. The radix PWC and DERAT entries integrate with translation analysis, while the marked data cycle event integrates with sampled memory latency analysis.

The threshold and flush events can feed higher-level performance diagnosis when combined with pipeline, frontend, and memory events from neighboring POWER9 JSON files.

## Risks

The category name may be misleading because none of the visible event names is a conventional floating-point operation counter. This increases the risk that users or maintainers overlook these events when searching by functional area.

The event set is small and heterogeneous, so automated grouping or documentation should rely on the event names and descriptions rather than only on the file path.

## Test/Build Signals

`jq` parsing succeeds for this source file, and the file contains 6 event records. The discovered schema keys are `BriefDescription`, `EventCode`, and `EventName`.

Useful checks include JSON syntax validation, unique `EventName` validation, non-empty descriptions, and perf PMU event generation for POWER9.
