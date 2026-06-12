# Research: sources/linux/tools/perf/builtin-diff.c

## Purpose

`builtin-diff.c` implements `perf diff`, the command that compares two or more perf.data files. It opens each input as a `perf_session`, processes samples into histograms, matches equivalent events and histogram entries across files, computes differences, and prints differential profile columns.

## Important APIs and Data Structures

- `struct perf_diff` owns the command `perf_tool`, optional time ranges, branch-stack capability state, and stream mode flag.
- `struct data__file` wraps each input `perf_data`, `perf_session`, current `hists`, optional `evlist_streams`, and per-file diff HPP column formatters.
- `struct diff_hpp_fmt` adapts perf's histogram printing API for command-specific columns such as baseline, period, delta, ratio, weighted diff, formula, cycles, and cycles histogram.
- `diff__process_sample_event()` is the primary sample callback. It applies time and CPU filters, resolves samples to symbols, and adds entries to normal, block-cycle, or stream histograms depending on `compute`.
- Compute helpers include `compute_delta()`, `compute_ratio()`, `compute_wdiff()`, block/cycles comparison helpers, and HPP formatting callbacks such as `hpp__color_delta()`.
- Entry points are `cmd_diff()`, `data_init()`, `check_file_brstack()`, `ui_init()`, and `__cmd_diff()`.

## Control Flow

`cmd_diff()` initializes histogram support, configures the `perf_tool` callbacks, reads `diff.*` config, parses command-line options, initializes symbol handling, and maps input arguments to `data__files`. It opens each file briefly in `check_file_brstack()` to verify that cycle and stream modes are supported by branch-stack data.

For normal diff modes, `ui_init()` registers baseline and comparison HPP columns, configures diff sorting, and `setup_sorting()` installs the requested symbol sort keys. `__cmd_diff()` opens every session, parses optional time windows, builds a CPU bitmap when requested, processes all events through `diff__process_sample_event()`, collapses hists, and then calls `data_process()`.

`data_process()` iterates baseline evsels, finds matching evsels in every other input by type/config, matches histogram entries with `hists__match()`, links unmatched entries when needed, disables callchain sorting for diff output, precomputes comparison values, resorts, and prints the result. In stream mode, `__cmd_diff()` builds `evlist_streams` and `stream_process()` compares paired event streams instead of printing normal histograms.

## Dependencies

This file depends heavily on perf utility layers: `util/session.h`, `util/tool.h`, `util/hist.h`, `util/evsel.h`, `util/evlist.h`, `util/sort.h`, `util/symbol.h`, `util/time-utils.h`, `util/annotate.h`, `util/block-info.h`, `util/spark.h`, and `util/stream.h`. It also uses global perf command state such as `input_name`, `quiet`, `verbose`, `dump_trace`, `sort_order`, `symbol_conf`, `callchain_param`, and guest-mode defaults.

## Integration Points

`perf diff` integrates with the generic perf.data reader via `perf_session__new()` and `perf_session__process_events()`, with symbol filtering and resolution through `symbol__init()` and `machine__resolve()`, with histogram output through the perf HPP registry, and with branch-stack/block analysis through `hist__account_cycles()` and block-info helpers. It also honors common filtering controls for DSOs, comms, symbols, PID/TID, CPU, percentage display, symfs, kallsyms, and time windows.

## Risks

Event matching only compares event type and config, so files with semantically different but same-config evsels can be paired. Cycle and stream modes require branch stacks in every file and fail otherwise. Time parsing has separate absolute and percentage modes, including per-file absolute slices split by `:`, so malformed multi-file ranges can silently change which samples are compared if not rejected. Custom HPP columns depend on `data__files` pointer arithmetic in `fmt_to_data_file()`, making layout assumptions important. Stream mode supports only the baseline/pair two-file model described in the comments.

## Test and Build Signals

Build signals include successful compilation with histogram, annotate, branch-stack, block-info, stream, and spark support. Functional signals include `perf diff old new` producing baseline and delta columns, `-c ratio`, `-c wdiff:w1,w2`, `-c cycles`, `--cycles-hist`, `--stream`, `--time`, and `--cpu` accepting valid inputs and rejecting unsupported branch-stack modes. Regression checks should compare behavior with two files, more than two files, missing matching evsels, filtered symbols, and empty or unmatched histograms.
