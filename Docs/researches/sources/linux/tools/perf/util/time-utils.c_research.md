# Research: sources/linux/tools/perf/util/time-utils.c

## Purpose
Parses absolute, relative, and percentage-based time ranges and provides timestamp formatting helpers.

## Important APIs/Data Structures
- Primary symbols visible in this file: perf_time_interval, perf_session, timeval, tm, parse_nsec_time(), parse_timestr_sec_nsec(), split_start_end(), perf_time__parse_str(), perf_time__parse_strs(), parse_percent(), set_percent_time(), percent_slash_split(), percent_dash_split(), int(), percent_comma_split(), one_percent_convert(), perf_time__percent_parse_str(), perf_time__skip_sample().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Strings are split into start/end intervals, parsed to nanoseconds, converted from percentages using session first/last sample times, and later used to decide whether samples should be skipped.

## Dependencies
- Direct includes observed in the file: <stdlib.h>, <string.h>, <linux/string.h>, <sys/time.h>, <linux/time64.h>, <time.h>, <errno.h>, <inttypes.h>, <math.h>, <linux/ctype.h>, "debug.h", "time-utils.h", "session.h", "evlist.h".
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Used by report/script/time-filtering paths that operate on perf_session evlist sample boundaries.

## Risks
Comma parsing, overlap detection, percent rounding, missing first/last sample timestamps, and relative-time offsets can reject valid input or drop wrong samples.

## Test/Build Signals
- Add coverage for sec.nsec parsing, multiple ranges, percentage slices, overlapping ranges, relative mode, zero timestamps, and timestamp formatting.
