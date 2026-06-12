# Research: sources/linux/tools/perf/util/time-utils.h

## Purpose
Declares perf_time_interval and the parsing/filtering/formatting API for time-based sample selection.

## Important APIs/Data Structures
- Primary symbols visible in this file: perf_time_interval, perf_session, timespec, parse_nsec_time(), perf_time__parse_str(), perf_time__percent_parse_str(), perf_time__skip_sample(), perf_time__ranges_skip_sample(), perf_time__parse_for_ranges_reltime(), perf_time__parse_for_ranges(), timestamp__scnprintf_usec(), timestamp__scnprintf_nsec(), fetch_current_timestamp(), rdclock().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Callers allocate ranges, parse command-line strings against a session, use skip helpers during sample processing, and format timestamps for display.

## Dependencies
- Direct includes observed in the file: <stddef.h>, <time.h>, <linux/types.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Includes only basic time/Linux types and forward declares perf_session to keep consumers light.

## Risks
The open-ended interval convention uses zero as unset, which can be confused with real timestamp zero.

## Test/Build Signals
- Compile all time-filter users and run parser tests for null, empty, absolute, relative, and percent inputs.
- Review build matrix coverage because this file contains preprocessor-gated paths.
