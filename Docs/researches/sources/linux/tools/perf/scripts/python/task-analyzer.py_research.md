# Research: sources/linux/tools/perf/scripts/python/task-analyzer.py

## Purpose
This script analyzes `sched:sched_switch` traces, printing task runtime rows and optional runtime summaries, extended inter-run timing, highlighting, filtering, and CSV output.

## Important APIs and Data Structures
`Task` represents one scheduled-in interval. `Timespans` tracks gaps between repeated task occurrences. `Summary` computes per-TID runs, accumulated runtime, mean, median, min, max, and optional inter-task maxima. Global `db` stores running tasks, per-CPU history, per-TID history, and global history. Argument state drives formatting and filtering.

## Control Flow
`trace_begin` parses and validates options, configures color, initializes `db`, and prints the task header unless summary-only. Each `sched__sched_switch` converts the perf sample timestamp to `Decimal`, applies time limits, finishes the previous task, and starts the next task. Finished tasks are printed unless filtered and are recorded for summary. `trace_end` prints summary if requested.

## Dependencies
It depends on perf trace modules through `PERF_EXEC_PATH`, `Core`, `decimal`, `argparse`, `string`, and stdout/file handles for CSV modes.

## Integration Points
The only substantive tracepoint integration is `sched__sched_switch`. It uses perf sample dict timestamps rather than `common_secs/common_nsecs` for precision.

## Risks
There are apparent duplicated tokens in `_fmt_body` (`else:` repeated) in the inspected source, which would be syntax-sensitive if present literally. `_record_cleanup` rebinds only a local variable and does not trim caller lists. Filtering ignores PID despite help text mentioning PID in some places. Open CSV files are not explicitly closed.

## Test and Build Signals
No direct unit test exists. Runtime validation is `perf record -e sched:sched_switch -a -- sleep N` followed by `perf script report task-analyzer` with summary and CSV option variants.
