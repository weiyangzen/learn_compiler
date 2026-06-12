# Research: sources/linux/tools/tracing/rtla/src/osnoise_hist.c

## Purpose
This file implements `rtla osnoise hist`, a per-CPU histogram mode for operating-system noise samples. It uses kernel tracefs hist triggers for `osnoise:sample_threshold`, reads the histogram, and prints bucketed counts plus summary statistics.

## Important APIs/Data Structures
Important structures are `osnoise_hist_cpu` with samples/count/min/sum/max and `osnoise_hist_data` with tracefs hist handle, per-CPU histograms, entry count, and bucket size. Key functions include `osnoise_alloc_histogram()`, `osnoise_init_trace_hist()`, `osnoise_read_trace_hist()`, `osnoise_print_stats()`, `osnoise_hist_parse_args()`, `osnoise_init_hist()`, `osnoise_hist_enable()`, and `osnoise_hist_main_loop()`.

## Control Flow
The parser sets microsecond output, default bucket size 1, default 256 entries, and handles osnoise, trace, histogram, event, warmup, buffer, and action options. Enablement starts a tracefs hist trigger before calling `osnoise_enable()`. The main loop delegates to `hist_main_loop()` and then reads the tracefs histogram file into in-memory per-CPU counters. Printing emits optional header, buckets, overflow row, and summary rows.

## Dependencies
It depends on libtracefs histogram APIs, trace event parsing, common RTLA helpers, osnoise config, and root tracefs access. It uses `get_llong_from_str()`, `trace_event_add_filter()`, and `trace_event_add_trigger()` from helper modules.

## Integration Points
`osnoise.c` dispatches `osnoise hist` to `osnoise_hist_ops`. `common.c` owns the loop, threshold actions, and cleanup. Trace-output actions can create an auxiliary record instance.

## Risks
Histogram parsing searches text patterns in the tracefs `hist` file, so kernel formatting changes can break collection. Large `entries` values allocate per-CPU arrays and can consume memory. `--no-index` without `--with-zeros` is rejected because it would make sparse rows ambiguous.

## Test/Build Signals
Signals include `rtla osnoise hist`, bucket/entry option validation, tracefs hist trigger creation/destruction, nonzero count/min/avg/max rows under load, `--with-zeros` output, and threshold stop/continue actions.
