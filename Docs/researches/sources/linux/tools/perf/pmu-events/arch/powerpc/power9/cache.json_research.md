# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power9/cache.json

## Purpose

This file defines a compact group of POWER9 perf PMU events centered on cache, miss, and completion-stall behavior. Its 21 records cover instruction cache reload sources, marked data reload cycle counts, DTLB and PTEG reload observations, threshold events, branch mispredict completion, and load-related completion stalls.

## Important APIs/Data Structures

The file is a top-level JSON array of event descriptor objects. Each object has `EventCode`, `EventName`, and `BriefDescription`.

Important event families include `PM_INST_FROM_*` for instruction cache reload source attribution, `PM_CMPLU_STALL_*` for completion stalls caused by load misses or fixed-point work, `PM_MRK_*` for marked/sampled memory and translation events, and `PM_THRESH_EXC_*` for threshold counter state. The schema is simpler than the POWER8 translation file because it does not include `PublicDescription`.

The PMU event code strings, such as `0x300F4` and `0x4D016`, are the binding between the symbolic perf event names and POWER9 hardware event selectors.

## Control Flow

The file does not execute code. Consumers load the JSON array, create event descriptors from each object, and expose them by `EventName`. When a user or metric expression asks for `PM_CMPLU_STALL_DMISS_L2L3` or `PM_INST_FROM_RL4`, the event resolver maps that name to the event code in this file.

The apparent control model is declarative: the event file supplies raw facts, while perf's PMU event infrastructure handles parsing, lookup, display, and counter programming.

## Dependencies

This file depends on the POWER9 event JSON schema and on the POWER9 PMU accepting the listed event codes. Some names overlap conceptually with events in other POWER9 JSON files, so metrics and users depend on consistent spelling across the directory.

The descriptions use POWER9 cache locality terms such as local core L2/L3, remote L4, same node or group, and marked load. Those meanings are provided by the processor PMU model rather than by this JSON file.

## Integration Points

The file integrates with perf's POWER9 PMU event set under `tools/perf/pmu-events/arch/powerpc/power9`. It supports `perf list` style discovery, direct `perf stat -e <event>` use, and metric expressions that reference raw event names such as branch mispredict or completion-stall counters.

The events also connect cache behavior to CPI analysis: stall counters describe completion blocking, while reload-source counters explain where instruction or marked data fetches were served from.

## Risks

The file mixes cache-source events with threshold, branch, translation, and fixed-point stall events. That makes the file name a loose grouping rather than a strict taxonomy, so maintainers should avoid assuming every record is cache-only.

Marked events and cycle-duration events can be misinterpreted as ordinary occurrence counts. Any generated documentation should preserve the descriptions that distinguish cycles, marked requests, and reload counts.

## Test/Build Signals

`jq` parsing succeeds for this source file, and the file contains 21 event records. The discovered schema keys are `BriefDescription`, `EventCode`, and `EventName`.

Validation should check JSON syntax, unique event names, non-empty event codes, and successful perf PMU event table generation for the POWER9 directory. Metric validation should confirm that any expressions referencing these names resolve after generation.
