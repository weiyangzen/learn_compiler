# Research: sources/linux/tools/perf/scripts/perl/rw-by-pid.pl

## Purpose
`rw-by-pid.pl` reports read/write activity and errors grouped by PID.

## Important APIs and Data Structures
It maintains `%reads` and `%writes`, with per-PID totals, command names, requested bytes, completed bytes, counts, and error buckets. Handlers cover read/write syscall enter and exit events.

## Control Flow
Enter handlers store requested read/write sizes and command names. Exit handlers record successful read bytes or error return values. `trace_end` prints read counts, failed reads, write counts, failed writes, and unhandled event counts.

## Dependencies
It depends on perf Perl utilities and syscall tracepoint field ordering.

## Integration Points
The script is used with perf syscall traces to produce per-process IO summaries.

## Risks
Writes count requested bytes on entry rather than successful bytes on exit. PID reuse during long traces can merge data. Error hash access assumes nested hashes exist for PIDs with errors.

## Test and Build Signals
Run over read/write syscall enter and exit recordings; output should include sorted per-PID tables.
