# Research: sources/linux/tools/perf/scripts/perl/failed-syscalls.pl

## Purpose
`failed-syscalls.pl` reports failed system call counts grouped by command name.

## Important APIs and Data Structures
It defines `%failed_syscalls`, optional `$for_comm`, handlers `raw_syscalls::sys_exit` and `syscalls::sys_exit`, and `trace_end`.

## Control Flow
On syscall exit events, negative return values increment the count for `common_comm`. The alias handler forwards `syscalls::sys_exit` into the raw syscall implementation. At trace end, counts are sorted descending and optionally filtered by command.

## Dependencies
It imports perf Perl utility modules but uses only basic counting logic directly.

## Integration Points
It is designed for `perf script -s` over raw or named syscall exit tracepoints.

## Risks
Grouping by command name rather than PID can merge unrelated processes. It does not decode errno names despite importing utility modules. Input tracepoint availability varies by kernel.

## Test and Build Signals
Recording syscall exit events and running the script should print a "failed syscalls by comm" table.
