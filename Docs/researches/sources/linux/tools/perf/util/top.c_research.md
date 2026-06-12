# Research: sources/linux/tools/perf/util/top.c

## Purpose
Formats and resets the dynamic header displayed by perf top.

## Important APIs/Data Structures
- Primary symbols visible in this file: record_opts, target, evsel, perf_top__header_snprintf(), perf_top__reset_sample_counters().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
It computes sample rates and percentages from accumulated counters, appends selected event and target information, then clears interval counters.

## Dependencies
- Direct includes observed in the file: "event.h", "evlist.h", "evsel.h", "parse-events.h", "symbol.h", "top.h", "util.h", <inttypes.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Consumes perf_top state, evlist/evsel metadata, record options, target selection, and guest/host display flags.

## Risks
Division by zero and buffer truncation are guarded but target/event formatting changes can confuse interactive output.

## Test/Build Signals
- Run perf top in host-only, guest-enabled, PID, TID, UID, CPU-list, frequency, and period modes and verify header text and counter reset.
