# Research: sources/linux/tools/bpf/bpftool/perf.c

## Purpose
`perf.c` implements `bpftool perf show/list`, which scans processes for perf-event based BPF attachments such as tracepoints, kprobes, uprobes, and raw tracepoints.

## Important APIs/Data Structures
The central kernel API is `bpf_task_fd_query()`. The file tracks support with `perf_query_supported` and emits results via `print_perf_json()` or `print_perf_plain()`. It interprets `BPF_FD_TYPE_*` values and fields such as program ID, probe offset, probe address, and tracepoint or filename buffer.

## Control Flow
`do_perf()` dispatches subcommands. `do_show()` first probes `bpf_task_fd_query()` support by querying an arbitrary fd and expecting `ENOTSUPP`. If supported, `show_proc()` walks `/proc`, opens each numeric process `fd` directory, queries every numeric fd, and prints entries for fds that report attached BPF programs.

## Dependencies
The file depends on `/proc`, libbpf's `bpf_task_fd_query()` wrapper, Linux BPF fd type definitions, and bpftool `main.h` for command dispatch, errors, and JSON state.

## Integration Points
This subcommand complements object-centric bpftool views by finding live perf-event attachment owners in userspace processes.

## Risks
The scan is permission-sensitive and may miss processes or fds that cannot be opened. Kernel support probing depends on the historical `ENOTSUPP` value. `/proc` races are expected as processes and fds can disappear during scanning.

## Test/Build Signals
Builds with bpftool and libbpf. Runtime tests need root or sufficient ptrace/proc permissions plus BPF perf-event attachments. JSON mode should wrap all discovered entries in a single array.
