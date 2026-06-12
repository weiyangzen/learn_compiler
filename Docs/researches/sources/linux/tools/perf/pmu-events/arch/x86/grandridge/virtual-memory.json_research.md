# Research: sources/linux/tools/perf/pmu-events/arch/x86/grandridge/virtual-memory.json

## Purpose

This JSON file defines Grand Ridge core virtual-memory PMU aliases for perf. It contains 17 events for data TLB load misses, data TLB store misses, instruction TLB misses, and a load-head retirement signal related to DTLB misses. Unlike the Grand Ridge uncore files, these entries do not declare a `Unit` or `PerPkg`, indicating core PMU events rather than package-scoped uncore PMU events.

## Important APIs/Data Structures

The file is a top-level JSON array of event objects. Common fields include `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, and `SampleAfterValue`. The primary event families are `DTLB_LOAD_MISSES`, `DTLB_STORE_MISSES`, `ITLB_MISSES`, and `LD_HEAD`.

`SampleAfterValue` appears on these core events and provides the default sampling period used by perf for sampling workflows. The `Counter` field constrains generic core counter placement, while `EventCode` and `UMask` encode the hardware event selection.

## Control Flow

The file is declarative. Perf event processing reads each object and creates aliases for TLB miss and page-walk conditions. At runtime, selecting an alias programs the core PMU event code and mask. Suffixes describe the virtual-memory condition being counted, such as second-level TLB hits, completed page walks, page-size-specific walks, pending walks, instruction-walk misses, and retired loads blocked by a DTLB miss.

## Dependencies

The file depends on Grand Ridge core PMU support for the listed event codes and masks. It also depends on perf's core-event JSON schema, including `SampleAfterValue`. Because no `Unit` is declared, the entries depend on perf treating them as core PMU aliases associated with the architecture model rather than uncore unit aliases.

## Integration Points

These aliases integrate into the Grand Ridge core PMU event catalog and complement the uncore event files. They help distinguish front-end or memory-access slowdowns caused by address translation from cache, memory-controller, or I/O bottlenecks. The events are directly useful in perf stat and perf record workflows that investigate page-walk cost, TLB reach, and instruction versus data translation pressure.

## Risks

The absence of `Unit` and `PerPkg` is significant; adding those accidentally would change event placement semantics. TLB event families have similar suffixes for load, store, and instruction paths, so users must select the right address-translation path for the workload. Page-size-specific aliases can be misleading if interpreted without knowing whether the workload uses 4K, 2M, or 4M pages.

## Test/Build Signals

The file parses as valid JSON. Build validation should confirm that core events can omit uncore-only fields while retaining `SampleAfterValue`. Runtime signals include `perf list` showing `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, and `LD_HEAD.DTLB_MISS_AT_RET` on Grand Ridge and representative counting or sampling commands accepting the aliases.
