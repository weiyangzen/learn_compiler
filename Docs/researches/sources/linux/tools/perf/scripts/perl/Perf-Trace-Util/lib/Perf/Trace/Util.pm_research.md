# Research: sources/linux/tools/perf/scripts/perl/Perf-Trace-Util/lib/Perf/Trace/Util.pm

## Purpose
`Util.pm` provides small Perl utility functions shared by perf trace scripts.

## Important APIs and Data Structures
Exports include `avg`, `nsecs`, `nsecs_secs`, `nsecs_nsecs`, `nsecs_usecs`, `print_nsecs`, and `clear_term`, although only some of those names are implemented in this file. `$NSECS_PER_SEC` defines nanosecond conversion.

## Control Flow
Functions perform arithmetic formatting or terminal clearing. There is no global runtime setup beyond exporter metadata.

## Dependencies
It uses Perl 5.10, strict/warnings, and `Exporter`.

## Integration Points
Perl perf scripts use these helpers for latency calculations and periodic terminal refreshes, for example `wakeup-latency.pl` and `rwtop.pl`.

## Risks
The export list includes `nsecs_usecs` and `print_nsecs`, but this file defines `nsecs_str` instead, indicating possible stale API metadata. `avg()` does not guard against division by zero.

## Test and Build Signals
Importing the module and exercising scripts that call `avg`, `nsecs`, and `clear_term` validates practical coverage.
