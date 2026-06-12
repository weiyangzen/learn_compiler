# Research: sources/linux/tools/perf/util/thread_map.h

## Purpose
Exposes thread-map construction, formatting, comm population, membership, and removal helpers.

## Important APIs/Data Structures
- Primary symbols visible in this file: perf_record_thread_map, perf_thread_map, thread_map__fprintf(), thread_map__read_comms(), thread_map__has(), thread_map__remove().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Callers create maps from target options or events, optionally read comms, print them, query membership, then release via libperf ownership rules.

## Dependencies
- Direct includes observed in the file: <sys/types.h>, <stdio.h>, <perf/threadmap.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Bridges perf util code with libperf's perf_thread_map representation.

## Risks
The API mixes perf-util allocation with libperf map objects; callers must respect ownership and index validity after removal.

## Test/Build Signals
- Compile users against libperf headers and verify thread map round-trips through synthetic PERF_RECORD_THREAD_MAP events.
- Review build matrix coverage because this file contains preprocessor-gated paths.
