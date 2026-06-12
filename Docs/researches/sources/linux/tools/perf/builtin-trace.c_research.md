# Research: sources/linux/tools/perf/builtin-trace.c

## Purpose

`builtin-trace.c` implements `perf trace`, a strace-like command that traces syscalls, tracepoints, page faults, scheduler runtime, BPF-augmented syscall payloads, and previously recorded `perf.data` input. It owns command-line parsing, event creation, live event polling, replay processing, syscall argument beautification, per-thread state, and optional syscall summary reporting.

## Important APIs/Data Structures

- `cmd_trace()` is the builtin entry point declared by `builtin.h`.
- `struct trace` is the top-level command context. It owns the `perf_tool`, `evlist`, host machine/env, syscall table cache, event selectors, filters, output file, BTF state, summary state, page-fault counters, ordered-events queue, and display flags.
- `struct syscall` caches one syscall number/name pair for an ELF machine, including tracepoint format, argument fields, argument formatters, BPF programs, and flags such as `is_exit`, `is_open`, and `nonexistent`.
- `struct syscall_fmt` and `struct syscall_arg_fmt` define syscall-specific formatting, aliases, BPF program names, argument names, masks, BTF parsing hooks, and string-to-value filter expansion.
- `struct thread_trace` is per-thread private state. It tracks pending syscall entry text/time, fd-to-path cache, open filename augmentation, runtime/page-fault counters, return-value formatting, and optional syscall stats.
- `struct evsel_trace`, `struct syscall_tp`, and `struct tp_field` attach decoded tracepoint field accessors to `evsel->priv`.
- Main handlers include `trace__sys_enter()`, `trace__sys_exit()`, `trace__event_handler()`, `trace__pgfault()`, `trace__sched_stat_runtime()`, `trace__vfs_getname()`, `trace__process_sample()`, and `trace__handle_event()`.

## Control Flow

`cmd_trace()` initializes defaults, signal handlers, the ordered event queue, the event list, and perf config. Command-line parsing splits `-e/--event` input into syscall qualifiers and regular perf events. If no explicit event or page-fault mode is selected, syscall tracing is enabled by default. When syscall tracing can use augmentation, `augmented_syscalls__prepare()`, `trace__add_syscall_newtp()`, and `augmented_syscalls__create_bpf_output()` add raw syscall tracepoints and BPF output support.

For live tracing, `trace__run()` builds the event list. It adds raw syscall tracepoints unless raw BPF augmentation already covers them, optional `probe:vfs_getname*`, software page-fault events, and `sched:sched_stat_runtime`. It creates thread/cpu maps, initializes symbols and thread private destructors, prepares workload execution when a command is supplied, opens events, installs PID/syscall filters, initializes BPF program-array maps, expands symbolic filters, mmaps the evlist, starts the workload, and then polls all perf mmaps. Each record is parsed by `trace__deliver_event()` or queued through ordered events when `--sort-events` is active.

Sample records flow through `trace__handle_event()` to an evsel handler. Syscall entry events resolve the thread and syscall metadata, decode raw arguments, merge augmented payloads when available, build a pending entry string, and remember entry time. Syscall exit events resolve the matching thread and syscall, compute duration, update fd path state and summaries, apply failure/duration/callchain filters, print the saved call with return value, and optionally print callchains. Generic tracepoints use either libtraceevent printing or the local beautifier path. Page-fault and scheduler handlers update their own counters and summaries.

For replay, `trace__replay()` opens `input_name` as a `perf_session`, installs `perf_tool` callbacks, initializes raw syscall handlers from the recorded evlist, assigns page-fault handlers, and calls `perf_session__process_events()`. `trace__record()` is a subcommand shim that builds a `perf record` argv with raw syscall/page-fault events and a filter excluding the perf command itself.

## Dependencies

- Perf core utilities: `evlist`, `evsel`, `machine`, `thread`, `session`, `record_opts`, `parse-events`, `trace-event`, `syscalltbl`, `callchain`, `ordered_events`, `hashmap`, `stats`, cgroups, and symbol resolution.
- Tracefs/libtraceevent formats provide field offsets and tracepoint metadata.
- Optional libbpf/BTF support powers syscall augmentation, BPF output events, BPF summary mode, and generic BTF pretty printing.
- Linux perf_event ABI supplies event records, software page-fault events, mmap buffers, sample types, and tracepoint payloads.
- Beauty helpers under `trace/beauty` format flags, fd paths, enums, string arrays, buffers, and syscall-specific values.

## Integration Points

- Registered from the perf builtin dispatcher through `cmd_trace()`.
- Uses `cmd_record()` for `perf trace record`.
- Uses `perf_config()` keys such as `trace.add_events`, `trace.show_timestamp`, `trace.show_duration`, `trace.show_arg_names`, `trace.show_zeros`, `trace.show_prefix`, `trace.no_inherit`, `trace.args_alignment`, and `trace.tracepoint_beautifiers`.
- Integrates with `augmented_syscalls__*` and `trace_*_bpf_summary()` helpers for BPF augmentation and summaries.
- Uses tracepoint filters for syscall qualifiers and PID filtering; symbolic filter values can be expanded via syscall argument `strtoul` callbacks.
- Stores per-thread trace state using `thread__set_priv_destructor(thread_trace__delete)`.
- Resolves kernel addresses through a custom resolver that warns once when `kptr_restrict` blocks symbols.

## Risks

- `builtin-trace.c` has many mode combinations: live vs replay, raw syscalls vs named syscall tracepoints, BPF augmentation vs unaugmented tracepoints, summary-only vs printing, and sorted vs direct delivery. Changes in shared setup code can easily affect only one path.
- Syscall argument decoding depends on tracefs field layouts, endian handling, and raw payload alignment. The file explicitly copies unaligned syscall and augmented data to avoid unsafe accesses.
- The syscall table cache is keyed by syscall id and ELF machine, but the total summary hashmap is noted as host-machine-only and can mix statistics for multiple ABIs.
- fd-to-path beautification depends on observing `close` and `open`-style syscalls; the code disables path reuse when `close` is not traced, but partial syscall filters can still reduce fidelity.
- BPF augmentation relies on libbpf availability, vmlinux BTF, program title matching, map updates, and heuristics for pointer argument sizes.
- Static buffers are used in some formatting and augmented-argument paths with assumptions about single-threaded event handling.

## Test/Build Signals

- Build coverage depends on feature combinations: with and without `HAVE_LIBBPF_SUPPORT`, with BTF, with libtraceevent, and with DWARF unwind support.
- Useful runtime signals include `perf trace`, `perf trace -e <syscall>`, `perf trace -e <tracepoint>`, `perf trace record`, `perf trace -i perf.data`, `perf trace --summary`, `perf trace --errno-summary`, `perf trace --pf maj|min|all`, and `perf trace --sort-events`.
- Verbose mode reports BTF load status, unknown syscalls, filter expansion, BPF program reuse, and tracepoint/filter setup details.
- Error paths print tracefs open failures, evlist mmap/open failures, filter application failures, target validation failures, and symbol initialization problems.
- `--print-sample`, `--tool_stats`, callchain options, and `--max-events` provide additional validation hooks for event decoding and loop termination.
