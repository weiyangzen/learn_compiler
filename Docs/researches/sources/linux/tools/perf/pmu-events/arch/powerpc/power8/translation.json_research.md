# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power8/translation.json

## Purpose

This file defines the POWER8 translation-related perf PMU events. Its 29 JSON records describe data ERAT misses, data TLB misses, aggregate TLB misses, LSU DERAT misses, and page table entry group reload sources for data-side translation activity. The entries let perf expose named counters such as `PM_DERAT_MISS_4K`, `PM_DTLB_MISS_64K`, and `PM_DPTEG_FROM_LMEM` without hard-coding those event names in executable code.

## Important APIs/Data Structures

The file is a top-level JSON array. Each element is an event descriptor with `EventCode`, `EventName`, `BriefDescription`, and `PublicDescription`.

`EventCode` is the hexadecimal selector used by the PMU event backend. `EventName` is the stable perf-facing symbolic name. `BriefDescription` supplies concise user-facing documentation. `PublicDescription` is present on all records in this file but is empty, so consumers should not rely on it for additional detail.

The event set is organized around POWER8 translation sources and page sizes: `PM_DERAT_MISS_*` and `PM_DTLB_MISS_*` split misses across 4K, 64K, 16M, and 16G pages, while `PM_DPTEG_FROM_*` events classify where a PTE was fetched from, including local L2/L3, local memory, remote or distant L2/L3, L4, off-chip cache, and memory.

## Control Flow

There is no executable control flow in the file. A perf PMU event table generator or runtime loader can parse the array, validate each record, and register each `EventName` to the corresponding `EventCode` and description. At use time, selecting an event such as `PM_DPTEG_FROM_L3` resolves to the PMU code and description defined here.

The practical flow is data driven: parse JSON, iterate event descriptors, index by event name, and hand the event code to the POWER PMU programming path when the user requests a counter.

## Dependencies

The file depends on the perf PMU event JSON schema accepting `EventCode`, `EventName`, `BriefDescription`, and optional or empty `PublicDescription`. It also depends on POWER8 PMU semantics for translation counters, especially the distinction between ERAT, DTLB, TLB, and PTEG reload events.

There are no references to other JSON files from this file. Any derived metrics that use these event names would depend on the names remaining stable.

## Integration Points

The file integrates with the POWER8 architecture-specific PMU event hierarchy under `tools/perf/pmu-events/arch/powerpc/power8`. It contributes named events to perf commands that list, resolve, or count POWER8 PMU events.

The page-size-specific events are likely useful to perf users comparing huge-page and base-page translation behavior. The `PM_DPTEG_FROM_*` events integrate with cache and memory locality analysis because translation reloads are attributed to local, remote, distant, cache, and memory sources.

## Risks

The empty `PublicDescription` fields reduce the amount of help text available to tooling that prefers public descriptions over brief descriptions. The event names also encode architectural details, so renaming them would break metric expressions or user scripts that refer to the symbolic names.

The file contains closely related counters with similar names, such as `PM_DPTEG_FROM_L2`, `PM_DPTEG_FROM_L2_MEPF`, and `PM_DPTEG_FROM_L2_NO_CONFLICT`; incorrect descriptions or event codes would be hard for users to detect without hardware validation.

## Test/Build Signals

`jq` parsing succeeds for this source file, and the file contains 29 event records. The discovered schema keys are `BriefDescription`, `EventCode`, `EventName`, and `PublicDescription`.

Useful validation signals are JSON syntax checks, duplicate `EventName` checks, non-empty `EventCode` checks, and perf PMU event table generation for the POWER8 event directory.
