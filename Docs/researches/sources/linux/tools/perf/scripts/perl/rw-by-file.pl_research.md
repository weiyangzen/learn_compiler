# Research: sources/linux/tools/perf/scripts/perl/rw-by-file.pl

## Purpose
`rw-by-file.pl` reports read and write request counts by file descriptor for a specified command name.

## Important APIs and Data Structures
It uses `$for_comm`, `%reads`, `%writes`, handlers `syscalls::sys_enter_read` and `syscalls::sys_enter_write`, and unhandled-event accounting helpers.

## Control Flow
The script requires a command argument. Read/write enter handlers filter by `common_comm`, then accumulate requested byte counts and call counts by file descriptor. `trace_end` prints read and write tables sorted by byte totals.

## Dependencies
It depends on perf Perl utility library paths and syscall tracepoint argument layout.

## Integration Points
It is a perf script report for syscall enter events. It complements `rw-by-pid.pl`, which aggregates by process instead of descriptor.

## Risks
File descriptors are not resolved to paths, and descriptor reuse can merge unrelated files over time. Only requested bytes are tracked, not successful returned bytes.

## Test and Build Signals
Run with syscall read/write enter events and a known command name; output should include descriptor-level read/write activity.
