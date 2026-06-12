# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power9/other.json

## Purpose

This file defines 467 POWER9 PMU event descriptors under the broad `other` category. It is the largest listed raw event file and acts as a catch-all for events spanning issue and dispatch holds, transactional memory, branch prediction, TLB and radix PWC behavior, cache and prefetch activity, marked load and instruction sources, L2/L3 internals, LSU slice behavior, interrupts, synchronization, thread priority, and run-mode counters.

## Important APIs/Data Structures

The file is a top-level JSON array. Each event descriptor has `EventCode`, `EventName`, and `BriefDescription`.

Major event families include `PM_L3_*` for L3 behavior, `PM_LSU*` and `PM_LS*` for load/store unit and slice events, `PM_MRK_*` for marked data and instruction observations, `PM_DATA_FROM_*` and `PM_INST_FROM_*` for reload source attribution, `PM_RADIX_PWC_*` for radix page walk cache activity, `PM_TM_*` for transactional memory, `PM_BR_*` for branches, and `PM_DISP_*` or `PM_ISU*` for dispatch and issue holds.

The file's API contract is the same as other raw POWER9 event files: stable symbolic event names mapped to PMU event-code strings and descriptions.

## Control Flow

There is no executable control flow in the JSON file. Perf tooling parses the array, registers each descriptor, and resolves user or metric requests by `EventName`.

Because the file is a catch-all, there is no semantic ordering among records. Control and dependency flow are imposed later by metric expressions or user-selected event groups.

## Dependencies

The file depends on the POWER9 PMU event schema and on hardware definitions for all listed event codes. It also depends on perf accepting a large heterogeneous event list in a single JSON file.

Many events are likely referenced by higher-level metrics because this file includes branch, cache, L2/L3, LSU, marked, translation, transactional memory, and synchronization counters. Metric expressions depend on the exact spelling of these event names.

## Integration Points

This file integrates with the POWER9 perf event catalog as the broad fallback group for events not placed in narrower category files. It supplies counters for deep hardware analysis, including L3 port and retry behavior, LSU queue and collision states, transactional memory progress, branch misprediction details, and synchronization or thread-state events.

It intersects with nearly every other POWER9 PMU event area. For example, translation events complement `translation`-style metrics, `PM_DATA_FROM_*` events complement memory locality metrics, and `PM_MRK_*` events complement marked sampling analysis.

## Risks

The main risk is category ambiguity. A user searching only specialized files may miss relevant events in `other.json`, while a tool assuming `other` events are low priority may hide important counters.

The size of the file increases the chance of duplicate names, stale descriptions, or event-code mistakes. Some records describe subtle hardware conditions, such as retries, slice-specific behavior, or transactional-memory states, where terse descriptions may not be sufficient for correct user interpretation.

Several event names are very similar across cache source, marked source, and cycle-duration variants. Automated checks should catch duplicates, but human review is still needed for semantic mix-ups.

## Test/Build Signals

`jq` parsing succeeds for this source file, and the file contains 467 event records. The discovered schema keys are `BriefDescription`, `EventCode`, and `EventName`.

Validation should include JSON syntax checks, unique event-name checks, non-empty event-code checks, and full POWER9 perf PMU event table generation. Because this file is large and feeds many likely metrics, unresolved metric references are an important downstream signal.
