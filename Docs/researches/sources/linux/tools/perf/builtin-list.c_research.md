# Research: sources/linux/tools/perf/builtin-list.c

## Purpose

`builtin-list.c` implements `perf list`, which displays available perf events, PMU events, SDT events, libpfm events when enabled, metrics, and metric groups. It supports human-readable output, raw name-only output, JSON output, PMU/unit filtering, glob filtering, descriptions, long descriptions, detailed encodings, and file output.

## Important APIs and Data Structures

- `cmd_list()` is the builtin entry point. It parses options, selects output callbacks, and dispatches event/metric category printing.
- `struct print_state` holds shared output configuration: file handle, PMU glob, event glob, booleans for name-only/descriptions/details/metrics, duplicate tracking, and last printed grouping labels.
- `struct json_print_state` embeds `print_state` and tracks whether a JSON comma separator is required.
- `struct print_callbacks` instances connect this builtin to shared printers such as `print_events()`, `perf_pmus__print_pmu_events()`, `print_sdt_events()`, `metricgroup__print()`, and `print_libpfm_events()`.
- `wordwrap()` and `fix_escape_fprintf()` are local formatting helpers for text and JSON strings.

## Control Flow

`cmd_list()` configures option flags, parses command-line options, optionally redirects output to a file, sets up the pager, and chooses default or JSON callback sets. For default output it initializes grouping state and the visited-metrics set; for JSON output it emits a JSON array through start/end callbacks.

With no category arguments, the command prints all events and, unless limited to a unit, metrics and metric groups. With category arguments, each token selects a branch: tracepoints, hardware, software, cache, PMU-only, SDT, metrics, metric groups, libpfm, tracepoint-style globs containing `:`, or general glob searches. Each branch temporarily sets `pmu_glob`, `event_glob`, `metrics`, or `metricgroups` and calls the shared printers.

`default_print_event()` filters deprecated, PMU, ABI, and glob-mismatched events, then prints topic-grouped events with optional descriptions and encoding details. `default_print_metric()` filters metric names/groups, prints metric group headers, avoids duplicate raw metric names, and prints descriptions/expressions/thresholds when requested. JSON callbacks perform the same filtering but emit object fields with escaping.

## Dependencies

The file depends on perf PMU/event/metric infrastructure: `util/print-events.h`, `util/pmus.h`, `util/pmu.h`, `util/metricgroup.h`, `util/pfm.h`, `util/tool_pmu.h`, `util/strlist.h`, and `util/strbuf.h`. It also uses subcmd parse-options, pager helpers, glob matching, and optional `HAVE_LIBPFM`.

## Integration Points

- Provides the callback implementation consumed by shared event and metric enumeration helpers.
- Uses PMU filtering through `perf_pmus__pmu_for_pmu_filter()` for hidden `--cputype` compatibility and visible `--unit`.
- Uses `describe_metricgroup()` for metric group descriptions.
- Coordinates pager behavior with `pager_in_use()`, `setup_pager()`, and `pager_get_columns()`.
- Exposes JSON output that downstream tools can consume for event and metric discovery.

## Risks

- JSON is hand-written; escaping is limited to string substitutions handled by `fix_escape_fprintf()`, so new field types require care.
- Several branches temporarily replace glob pointers and must restore/free them correctly.
- Output grouping depends on `last_topic` and `last_metricgroups`; missing initialization would affect formatting.
- Raw metric name output relies on `visited_metrics` to avoid duplicates.
- `--output` opens a file but this function does not visibly report all write errors or close-path failures.

## Test/Build Signals

Useful checks include `perf list`, `perf list --json`, `perf list --raw-dump`, category filters (`hw`, `sw`, `cache`, `tracepoint`, `pmu`, `metric`, `metricgroup`, `sdt`), glob searches, `--unit`, `--deprecated`, `--details`, `--long-desc`, and `--output`. Build coverage should include libpfm-enabled and libpfm-disabled configurations.
