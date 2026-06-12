# Research: sources/linux/tools/perf/scripts/perl/rwtop.pl

## Purpose
`rwtop.pl` periodically displays top read/write syscall activity by PID, similar to a live terminal report.

## Important APIs and Data Structures
It uses `%reads`, `%writes`, `$interval`, `$nlines`, `$print_pending`, SIGALRM handling, read/write syscall handlers, `print_check()`, `set_print_pending()`, and `print_totals()`.

## Control Flow
`trace_begin` installs a SIGALRM handler and starts periodic alarms. Event handlers call `print_check()` before accumulating data. When pending, `print_totals()` clears the terminal, prints top read/write rows, and resets accumulators.

## Dependencies
It imports `POSIX` signal APIs plus perf Perl utility modules. It depends on terminal escape handling via `clear_term()`.

## Integration Points
This is a live perf script report for syscall read/write tracepoints.

## Risks
Signal-driven reporting can interact with perf script execution timing. Counts reset each interval, so trace-end output may not represent totals. It tracks requested write bytes rather than successful writes.

## Test and Build Signals
Run with syscall read/write events and observe periodic refreshed top tables.
