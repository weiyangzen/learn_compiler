# Research: sources/linux/samples/bpf/task_fd_query_user.c

## Purpose
- User-space regression test for `bpf_task_fd_query()` over kprobe, kretprobe, uprobe, uretprobe, debugfs-created events, and perf-event-created probe events.

## Important APIs/Data Structures
- `progs[2]` and `links[2]` hold the BPF programs and auto-attach links loaded from the matching `_kern.o` file.
- `bpf_task_fd_query()` is the primary API under test; it returns event name/path, program id, BPF fd type, probe offset, and probe address.
- `bpf_find_probe_type()` and `bpf_get_retprobe_bit()` parse PMU metadata under `/sys/bus/event_source/devices/*`.
- `test_debug_fs_kprobe()`, `test_nondebug_fs_probe()`, and `test_debug_fs_uprobe()` cover the main query modes.
- `sys_perf_event_open()` and `bpf_program__attach_perf_event()` create perf-event-backed probe attachments.

## Control Flow
- `main()` loads kallsyms, opens and loads the paired BPF object, attaches each program, and then runs a fixed sequence of query checks.
- Debugfs kprobe checks query libbpf-created links and verify the returned symbol name, fd type, and zero offset/address fields.
- Non-debugfs checks construct `perf_event_attr` entries from PMU sysfs metadata, attach a BPF program to the perf event, and validate name-, offset-, or address-based query output.
- Uprobe coverage derives an executable file offset for `main()`, then tests both PMU and tracing debugfs event paths.
- Cleanup destroys every attached link and closes the loaded BPF object.

## Dependencies
- Requires libbpf, `bpf_util.h`, `perf-sys.h`, and `trace_helpers.h` from the samples BPF support code.
- Requires tracing/debugfs and PMU event source files for kprobe/uprobe metadata.
- Uses `/proc/kallsyms` for kernel symbol lookup and relies on the matching `task_fd_query_kern.o` object being built beside the executable.

## Integration Points
- Runs as a sample BPF user binary paired with a kernel BPF object whose two probe programs attach to block-layer symbols.
- Integrates with kernel tracing through `/sys/kernel/tracing/*_events` and with perf events through `perf_event_open()`.
- The expected fd types are `BPF_FD_TYPE_KPROBE`, `BPF_FD_TYPE_KRETPROBE`, `BPF_FD_TYPE_UPROBE`, and `BPF_FD_TYPE_URETPROBE`.

## Risks
- The uprobe offset calculation is an acknowledged shortcut based on executable layout and can fail with different compilers, linkers, PIE settings, or architectures.
- Hard-coded kernel symbols such as `bpf_check` and block request functions make the test sensitive to symbol renames or configuration.
- The test needs sufficient privileges and tracing filesystems mounted; failures can reflect environment rather than API regression.

## Test/Build Signals
- A passing run exits with status 0 after all `CHECK_AND_RET()` calls complete.
- Failure paths print `FAIL:` or `ERROR:` messages naming the query mode and often include `perror()` output.
- Build signal is successful compilation of both the user binary and the paired BPF object.
