# Research: sources/linux/tools/perf/builtin-script.c

## Purpose

`builtin-script.c` implements `perf script`, the command that reads `perf.data` or a pipe, decodes samples and sideband records, and emits textual event streams or dispatches events to scripting backends. It also supports script discovery/execution, generated Perl/Python scripts, dynamic library filters, instruction-trace synthesis options, per-event output files, raw trace dumping, and optional display of task, mmap, switch, namespace, cgroup, lost, BPF, and text-poke events.

## Important APIs and Data Structures

- `enum perf_output_field` defines the bitmask of printable fields, including comm, tid, pid, time, CPU, event name, trace payload, IP/symbol/DSO, branch stacks, registers, instruction bytes/disassembly, synthetic records, metrics, source code, IPC, page sizes, cgroup, virtual CPU, and latency-related fields.
- `struct perf_script` is command state. It embeds `struct perf_tool`, holds the active `perf_session`, output-mode flags, per-event dump state, event-switch filter, CPU/thread maps, event-name width, and parsed time ranges.
- `all_output_options[]` maps user-facing `-F/--fields` names to `enum perf_output_field` bits.
- The `output[]` table stores per-output-type defaults and user overrides for hardware, software, tracepoint, raw, breakpoint, synth, and other event classes. It also records invalid field masks and IP-printing options.
- `struct evsel_script` is per-event-selector output state for per-event dump files and sample counters.
- `struct scripting_ops *scripting_ops` selects the active scripting backend. Backend callbacks handle script generation, start/stop/flush, sample events, stat records, intervals, context switches, and auxtrace errors.
- `struct itrace_synth_opts` is configured in `cmd_script()` and the parse helpers to synthesize instruction, call, and call/return traces from auxtrace data.

## Control Flow

- `cmd_script()` defines all command-line options, initializes scripting backends, parses subcommands (`record`, `report`) and script names, validates symbol arguments, handles top-level script wrappers, and either executes shell scripts or opens a perf session for normal processing.
- For wrapper scripts, the command locates `*-record` and `*-report` scripts, sets up pipes for live record/report flows when needed, and `execvp()`s `/bin/sh` with generated argv.
- Normal processing initializes `script.tool` callbacks, opens a `perf_session`, optionally prints header information, initializes symbols, configures sample type/callchain behavior, parses CPU and time filters, starts dlfilters and scripting backends, validates output fields, initializes event-switch filtering, and calls `__cmd_script()`.
- `__cmd_script()` conditionally overrides sideband callbacks based on display flags, prepares per-event dump files, processes session events, prints per-event dump stats, and reports debug timestamp disorder counts.
- `process_sample_event()` is the main sample path. It initializes address locations, runs an early dlfilter, applies time and CPU filters, optionally checks timestamp ordering, resolves sample addresses, applies symbol/event filters, checks event-switch state, runs the regular dlfilter, and then either calls `scripting_ops->process_event()` or local `process_event()`.
- `process_event()` emits the text format. It prints common sample prefixes, period, event name, flags, tracepoint data, synthetic data, address/data source/weight/cgroup/IP/register/branch-stack/BPF/instruction/page-size/IPC fields, optional source code, and metrics according to the active `output[]` mask.
- Attribute and sideband callbacks (`process_attr`, `process_comm_event`, `process_mmap_event`, `process_switch_event`, stat handlers, auxtrace handlers, map handlers, throttle handlers) either print requested records or keep perf's internal session state current.
- `parse_output_fields()` implements the `-F` grammar for per-type fields, `+field`/`-field` modifications, wildcard changes, invalid-field checks, and conflict detection between additive/removal and full override forms.

## Dependencies

The file depends on perf's session, tool, evlist, evsel, symbol, thread, map, auxtrace, dlfilter, record, stat, metric, mem-info, cgroup, srcline, annotation, and event-switch utilities. It uses `subcmd` option parsing, pager and exec-path helpers, Linux bitmap/string/zalloc/time helpers, libtraceevent when available, zstd session decompression setup, signal handling, filesystem operations, directory scanning for script discovery, and process control APIs such as `pipe()`, `fork()`, `dup2()`, and `execvp()`.

## Integration Points

- Exports `cmd_script()` as the builtin entry point, and is also invoked by `perf sched script`.
- Consumes perf data through `perf_session__new()` and `perf_session__process_events()` using a populated `struct perf_tool` callback table.
- Integrates with `cmd_record()` indirectly for `perf script record` when no matching record script is found.
- Integrates with scripting backends through `setup_perl_scripting()`, `setup_python_scripting()`, `script_spec__lookup()`, backend `generate_script()`, `start_script()`, event/stat callbacks, `flush_script()`, and `stop_script()`.
- Integrates with dlfilter through `dlfilter__new()`, `dlfilter__start()`, `dlfilter__filter_event_early()`, `dlfilter__filter_event()`, and cleanup.
- Integrates with auxtrace by setting `session->itrace_synth_opts`, handling `auxtrace_info`, `auxtrace`, and `auxtrace_error`, and enabling thread-stack reconstruction for call indentation or graph filters.
- Uses traceevent formatting and function resolution when tracepoint payload printing is enabled and libtraceevent is present.

## Risks

- Output-field validity depends on sample attributes. `evsel__check_attr()` disables or rejects fields that were not recorded, so user-visible output can change based on how `perf record` was run.
- The `-F` parser has several modes (`type:fields`, wildcard, `+field`, `-field`, `none`) with conflict rules; small changes can break compatibility with established `perf script` output formats.
- Text output depends on symbol, map, DSO, source-line, callchain, and traceevent resolution. Missing build IDs, kallsyms, vmlinux, guest paths, or trace data can degrade output without making the session unreadable.
- Script wrapper execution uses pipes, fork, and `execvp()`; argument partitioning between record and report scripts must remain correct, especially for scripts with required report arguments.
- `process_sample_event()` owns several filters in order: dlfilter, time, debug, CPU, address resolution, symbol/event filters, event-switch filter, and second dlfilter. Reordering can change semantics or cost.
- Per-event dump reuses `evsel->priv` for `struct evsel_script`; the file comments note this area is overloaded, so interactions with other evsel-private users are a maintenance risk.
- Debug mode bypasses normal processing after timestamp-order checks, which is intentional but can surprise tests expecting output.

## Test and Build Signals

- Build signal: this file should compile in `tools/perf` with optional sections gated by libtraceevent availability.
- Basic runtime signal: `perf script -i perf.data` should print samples, while `--header`, `--header-only`, `--show-info`, `-D`, and `--dump-unsorted-raw-trace` should exercise session metadata and raw-dump paths.
- Field-format tests should cover default output, `-F` full overrides, typed fields such as `trace:`, additive/removal forms, `none`, invalid fields for event types, and recorded-data missing-field hints.
- Filtering tests should cover `--cpu`, `--time`, `--comms`, `--pid`, `--tid`, `--dsos`, `--symbols`, `--addr-range`, event-switch options, and dlfilter acceptance/rejection.
- Scripting tests should cover `-l`, `-s`, `--gen-script`, top scripts, `record`/`report` wrappers, Python/Perl backend start/flush/stop paths, and error handling for unknown languages or missing scripts.
- Auxtrace tests should cover `--itrace`, `--insn-trace`, `--xed`, `--call-trace`, `--call-ret-trace`, `--stitch-lbr`, and interactions with `--max-stack`.
- Sideband output tests should cover task, mmap, switch, namespace, cgroup, lost, round, BPF, and text-poke event display flags, plus `--per-event-dump` file creation and sample counts.
