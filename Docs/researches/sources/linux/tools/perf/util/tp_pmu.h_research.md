# Research: sources/linux/tools/perf/util/tp_pmu.h

## Purpose
Declares the tracepoint PMU callback interfaces and event discovery helpers.

## Important APIs/Data Structures
- Primary symbols visible in this file: int(), tp_pmu__id(), tp_pmu__for_each_tp_event(), tp_pmu__for_each_tp_sys(), perf_pmu__is_tracepoint(), tp_pmu__for_each_event(), tp_pmu__num_events(), tp_pmu__have_event().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Callers iterate systems, iterate events within a system, or ask for full PMU event enumeration/count/existence.

## Dependencies
- Direct includes observed in the file: "pmu.h".
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Bridges tracepoint filesystem discovery with generic PMU event callback consumers.

## Risks
Callbacks control traversal termination; consumers must propagate nonzero returns intentionally.

## Test/Build Signals
- Compile PMU listing users and validate callback short-circuiting, count accuracy, and have_event parsing.
- Review build matrix coverage because this file contains preprocessor-gated paths.
